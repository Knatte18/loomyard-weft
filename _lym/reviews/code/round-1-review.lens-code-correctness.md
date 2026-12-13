```yaml
lens: code-correctness
outcome: reported
```

**Per-function cases (code-correctness lens)**

- `proc.QuitProcess` (linux): pid of a live process → SIGQUIT is sent and the raw error is returned. Correct. Windows → `ErrUnsupported`. Correct.
- `ender.quitRecord`:
  - On windows, with pid set to callerPID, or with pid an ancestor, it returns nil, nil. Correct.
  - When the list fails, the error is returned. Correct.
  - When the pid is unlisted, it returns nil, nil. Correct.
  - When stats are unsupported, it returns nil. When stats fail, the error is wrapped. Correct.
  - When the record is a zombie or carries another start time, `hasRunning` is false and nothing is sent. Correct.
  - When `quitProcess` fails with EPERM, the error goes only into an Info line, the function still waits the full 5 s and returns nil, nil. The failure is swallowed (finding 4).
  - When the holder exits within the grace, it returns `Ended`. Correct in isolation, but it leaves the holder's group behind (finding 1).
  - When the holder outlives the grace, it returns nil, nil. Correct.
  - Several pids are awaited one after another, so the total wait is at most 5 s × n. The sum is correct.
- `endHolder`:
  - Empty pids: no quit and no copy, ended stays false, and the warning is logged. Correct.
  - Holder exits on the quit: ended is true, the copy runs, then `EndRecord` finds the record pruned and ends nothing. Wrong (finding 1).
  - `QuitRecord` error: logged, and the end goes on. Correct.
  - `EndRecord` error: it returns ended, stacks, err. The stacks value is then dropped by the caller (finding 3).
- `keepStalledStderr`:
  - Missing file → "". Correct.
  - Old mtime → "". Correct.
  - A stat error other than not-exist → content stays nil, err is set, the failure is logged and it returns "". Correct.
  - A file another writer touched after quitAt is copied and named as stacks. Wrong (finding 2).
- `lockAsHolder` truncate:
  - Missing file → ignored. Correct.
  - Truncate error → logged, and the lock is kept. Correct.
  - It truncates whatever another takeover has not yet copied (finding 2).
- `lockOrTakeOver`:
  - Ended, then acquired → the line names the stacks. Correct.
  - Ended, but the lock was taken by another pusher → no line names the kept file (finding 3).
  - endErr → stacks dropped (finding 3).
- `spawnPusher`:
  - Open fails → logged, and stderr goes to the null device. Correct.
  - Open succeeds → the child inherits a dup of the descriptor, and the parent's `defer Close` after `Start` is safe. Correct.
- `pusherRequest` Stderr → `stderrPath(t)`. Correct.

**Findings**

1. BLOCKING, design — `internal/runpusher/holder.go:153-170` with `internal/runproc/end.go` `quitRecord`.
   When the holder exits on SIGQUIT within the grace (the normal case for a Go process), its runproc record is pruned on the next list: `record.go:236-240` removes a record whose pid is not present.
   `EndRecord(dir, HubOwner, pid, …)` therefore lists no record for that pid, `planRecords` builds no group unit, and nothing is signalled.
   The holder was spawned with `Setsid` (`proc_linux.go:355-356`), so it leads its own group. Its children in that group, such as a hung `git push` or ssh (the likely cause of the stall), are left running as orphans.
   Before this change, `EndRecord` sent SIGTERM and then SIGKILL to the leader's whole group.
   The summary's claim that a git child the holder waits on keeps running until `EndRecord` ends it is false on this path.
   Fix: capture the holder's group (pgid and members) before the quit and end it after, or have `QuitRecord` leave `EndRecord` able to reach the group, for example by ending the group's remaining members inside runproc.

2. MEDIUM, design — `internal/runpusher/holder.go:188-193` (`keepStalledStderr`) and `holder.go:113` (the truncate).
   The mtime test accepts any write to the shared file after `quitAt - 1s`, not only the holder's dump:
   - The takeover pusher was itself spawned with stderr pointed at the same file. Its Warn lines reach that file, because the logger's stderr sink is at the Warn threshold outside tests (`logger.go:130-137`, `cmd/lym/main.go:235-238`). Its own `holder.go:157` warning written after the quit therefore makes an older holder's file, with no stacks in it, read as fresh, and that file is named as `stacks`.
   - Once the holder exits, the lock is free while `quitRecord` polls (up to 100 ms) and before the copy runs. A concurrently spawned pusher, or a second takeover, can take the lock in that window, and its `lockAsHolder` empties the file. That truncate also refreshes the mtime, so an empty or partial file is copied and named as the stalled holder's stacks.
   Fix: copy only when the content holds the SIGQUIT dump header (the repository already defines one as `sigquitMarker`, `websterengine/verifyhang.go:21`), and copy before anything can empty the file, for example by having the takeover re-take the lock or by checking for the marker.

3. MEDIUM, design — `internal/runpusher/holder.go:258-281` (`lockOrTakeOver`).
   `stacks` is logged only on the path where the end succeeded and this pusher then took the lock.
   On the other paths the kept `.stalled.stderr` is written but no log line names it:
   - `EndRecord` returns an error.
   - The holder is ended but another pusher takes the lock first.
   - `ended` is true but the lock does not come free.
   On the second of these, the next holder's truncate does not remove the copy, but the next takeover overwrites it, with nothing on record that it existed.
   The goal asks for the file to be named in the takeover's log line.
   Fix: log `stacks` whenever it is non-empty, whatever the lock outcome.

4. LOW, design — `internal/runproc/end.go` `quitRecord` (`err = e.quitProcess(pid)` followed by the Info log).
   A failed `quitProcess` (EPERM, or ESRCH from a race) is overwritten by the `await` result and goes only to an Info line, below the stderr threshold.
   The caller's warning "not sent SIGQUIT" (`holder.go:157`) never fires for that failure, and the function still waits the full 5 s grace.
   Fix: return the signal error, treating ESRCH as gone, before waiting.

Tool calls: 1 — a grep of `cmd/lym` and `internal/cliwire` for `SetVerbosity`, `SetOutput` and `LYM_LOG`, to confirm the threshold of a spawned pusher's stderr sink, which the manifest did not show. No throwaway repositories created.
