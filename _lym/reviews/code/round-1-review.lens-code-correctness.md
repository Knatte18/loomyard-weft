```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I traced each function and branch the diff adds or changes through concrete inputs.

**Cases run**

- **`gateslot.Pool.Inherited`** (`internal/gateslot/pool.go:483-507`):
  - **Empty value:** `Clean("")` gives `.`, whose dir is not the pool dir, so false. Correct.
  - **Missing `slot-5.lock`:** `os.Stat` fails, so false, and `lockIsHeld` is never reached, so no file is created. Correct.
  - **Lock file present but free:** `lockIsHeld` gives false, so false. Correct.
  - **Held, but the holder record is missing or unreadable:** `readHolder` reports not found or an error, so false. The nested call then acquires a slot of its own.
    - A real descendant cannot hit this. `tryAcquireSlot` (`pool.go:406-422`) writes the record right after taking the lock and before the holder returns, so before it can spawn children.
    - `Lease.Release` (`pool.go:536-546`) removes the record before unlocking. A concurrent release therefore reads as missing (false), and a re-acquire reads the new holder's pid, which is no ancestor (false). Correct.
  - **Record PID equals `os.Getpid()`:** true. Correct.
  - **Record PID is the parent or grandparent:** `IsAncestor` walks the ppid chain and returns true. Correct.
  - **Record PID 0, or a dead or unrelated pid:** false. Correct.
  - Every holder record gets its PID from `prepare` (`pool.go:158, 222` → `pool.go:277`), so no live writer leaves PID unset.
  - No tier or card-line path runs in a PID namespace. Only `farmserve/launch_linux.go` sets `CLONE_NEWPID`, and its pool holder and tier children share that namespace. So the ancestor walk compares pids from the same namespace.
- **`gateslot.readHolder`** (`pool.go:467-479`): missing file gives `(_, false, nil)`; a read error is wrapped; bad YAML gives the parse error naming the path. `Holders` keeps the error messages and the skip-on-missing behaviour it had before. Correct.
- **`proc.killTreePlatform`** (`internal/proc/tied_linux.go:62-110`):
  - PGID ≤ 1 gives false. An empty or bad start time fails to parse and gives false.
  - **Leader alive with the recorded start:** the scan finds the leader (start equals the record), sends SIGKILL to the group and returns true.
  - **Leader alive with another start (a reused pid):** returns false before the scan.
  - **Leader's stat unreadable or leader gone:** the leader check is skipped and the member scan runs. A member started at or after the record kills the group; one started before is left alone.
  - The record compares like with like. `StartTime` is `fields[19]` (`proc_linux.go:42-48`), field 22, and the record's PID equals its PGID (`tied_linux.go:32-33`). `statFieldsAfterName` guarantees at least 20 fields, so `leader[19]` cannot go out of range.
  - The kernel does not hand out a pid still in use as a pgid. So a reused leader pid whose start differs means the old group is empty, and refusing is right.
  - The old at-or-after member check is still needed for the dead-leader case and does not conflict with the exact leader match. Correct.
- **`detachRun.removeLine` / `runCard`** (`internal/gatecli/cardverify.go:220-232`):
  - The line fails to start before `Tied` fires: there is no file, `ErrNotExist` is ignored, fine.
  - Normal end, or cancel through an expired lease or a signal: `runTied` (`verifyrun/run.go:117-157`) calls `awaitGone()` before returning, so the group's end is awaited first, then the record is removed. Correct.
  - Panic: `removeLine` is skipped, the runner dies and the record stays. That is the case the record exists for: the runner is dead and the line may live on.
  - Normal end with a backgrounded member that outlives the shell: the record is now removed, so a later supersede no longer kills that member. This is what the goal's "remove `line.json` when the line ends" asks for, and the new `gatecli` doc line states it. Not a defect.
- **`stampSequence.next`** (`internal/gatecli/runstamp.go`):
  - Zero `last`: `now` is after `zero+1s`, so it returns `now`.
  - Same instant again: returns `last+1s`.
  - Clock stepped back: still `last+1s`, so stamps stay monotonic. The mutex covers concurrent calls.
  - `WriteRunRecord` has one production caller (`run.go:868`), so every record of the process draws from the sequence. Correct.
- **`execution.writeRecord`** (`run.go:861-875`): only the stamp source changed; the error path is unchanged. Correct.
- **`TestInherited`** (`pool_test.go:325-372`):
  - `noProcess = 4194305` is above Linux's largest possible pid (4194303), is not a multiple of four (Windows), and is above macOS's maximum.
  - The holder whose pid is `os.Getppid()` is a live parent.
  - The existence check before and after each call catches the old probe creating the missing lock file.
  - The parallel subtests finish before the parent's cleanups run. Correct.
- **`TestKillTree`** (`tied_linux_test.go:88-156`): `sh -c "sleep 60 & echo $!; wait"` puts `sleep` in the leader's group. With no job control the shell keeps one group.
  - Row 2: SIGKILL to the leader and `tied.Wait` reaping it leave `sleep` alone in the group.
  - Row 3: the record is one tick before the live leader's start, which matches a reused leader that started later. The old member check would have killed this group; the new leader check refuses.
  - Row 4: the leader is dead and the member started before the record, so nothing is killed.
  - In the no-kill rows, `tied.Kill` signals `-PGID` and still reaches the leaderless group. Correct.
- **`TestWriteRecord_TwoCallsOfOneProcessKeepEachRunsRecordAndLog`**: two executions with zero per-execution state write within the same second. The old code gives both the same stem and the second overwrites the first, so the test fails red. The new code passes. Other parallel tests drawing from the shared sequence only move it forward, so uniqueness still holds. Correct.
- **Detached integration test step** (`detachfront_integration_test.go:723-738`): it waits for `line.json` to appear, then expires the lease. Under the code above, `removeLine` runs before `runCard` returns, so before the exit file the test waits on. The absence assertion is therefore ordered correctly. Correct.

**Findings:** none.

One note outside this lens, for the handler: `pattern/PATTERN-gate-slot.md` says a crashed local build runs once more after the rerun delay. The new `gatecli/doc.go` bound names only one build step inside the hold. I did not read `runBuild` to confirm.

**Tool calls**
1. `proc_linux.go` `StartTime` and `cardverify/runner.go` `execute`: my context lacked the start-time field index and how the runner runs a line.
2. `verifyrun.RunTied` header: my context lacked the line's run path.
3. `verifyrun.runTied` body: to confirm `awaitGone` runs before return on the cancel and normal paths.
4. Grep for `CLONE_NEWPID` and `Unshareflags`, plus the `prepare` and `tryAcquireSlot` callers: to rule out a PID namespace between holder and nested call, and to confirm every holder record gets a PID.

No throwaway repositories were created.
