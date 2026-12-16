```yaml
lens: code-correctness
outcome: reported
```

code-correctness lens: I ran each branch the diff adds to `TestRun_FreshStartRespawnsTheChildOfACutRun` in `internal/dobbyengine/loop_test.go` with a concrete input and traced it step by step.

**Per function or branch: the case I ran, and whether it is correct**

1. **Setup: status file and marker writes.** Case: a fresh temp dir; the write to `statusPath` fails. `t.Fatalf` fires with a correct message. Normal case: correct.
2. **Fresh start → full pass.** Case: no state record, so at `loop.go:838` the PID is 0 and `owesAll` becomes true. `drivePasses` (`loop.go:871`) runs before the Tick seam, which cancels at tick 1. `recordOwed` sets `FullPassOwed`, and `planPass` returns `passFull` (`passes.go:205`). `SpawnPass` then gets `continuePass=false`. Correct, and the `[false]` assertion pins it.
3. **The row's `Call` inside the `SpawnPass` stub.** Case: `ReadStatus` reports running and found; the marker holds `"1\n"`.
   - `spawnConfirmed` sees pid 1, which is not the test's pid, so it reports false.
   - `driverAtWork`: `DriverStrand` reports dead, and the two lock seams default to false, so no driver is at work.
   - `progressTime` is zero and `respawns` is 0, below the cap, so the row must spawn.
   - Pause and owner are nil, so nothing holds the spawn. The marker is removed and `Spawn` runs, making `childSpawns` 1.
   - The status is read again (running, found). Notify is nil, so the notice step is off (`notice.go:229`) and `PairDir` is never reached. The running arm yields, and the stub sends `PassExit{}`.
   - Correct.
4. **Negative case: driver live.** Setting `DriverStrand` to report live makes the row adopt the child and spawn nothing, so `childSpawns` is 0 and the test fails. The dead-driver setup is load-bearing. Correct.
5. **Negative case: marker holds this process's pid, or existence alone counts as confirmed.** No spawn happens and the test fails, so the marker pins the pid check. Deleting the marker leaves the test passing, since an absent marker is also unconfirmed. Correct.
6. **Negative case: no pass, or a continue pass.** Both fail the test, through `childSpawns` 0 or the `[true]` flag. Correct.
7. **Error branch: `row.Call` returns an error, mapped to `PassExit{Code: 1}`.** Case: `Spawn` succeeds and the re-read then fails, for example "returned success but no status file". `childSpawns` is 1 and `continued` is `[false]`, so the test passes even though the pass failed. The pass failure is swallowed, which is finding 1.
8. **Notices assertion.** Case: a full pass on the dobby side, with no failure streak. `h.noticed()` is empty. Correct, but it only holds the dobby's own Notice seam; the row's Notify is nil and never reaches it.
9. **`DriverAlive` stub.** Case: a running child. `DriverAlive` is only called in the done arm (`innerrun.go:1201`), so the stub is never reached in this test. It is dead setup, finding 3.

**Findings**

1. **LOW · design** · `internal/dobbyengine/loop_test.go:67-70` and `:79`
   A `row.Call` error is turned into `PassExit{Code: 1}`, and nothing asserts that the pass succeeded. A row that respawns the child and then fails hard, such as an error after the spawn, still passes the test.
   - Fix: assert that `row.Call` returned no error, for example by recording `err` and checking it is nil, or check that the state record's `FailingPassCount` is 0.
   - Evidence: `loop_test.go:68-70`; post-spawn hard errors at `innerrun.go`, around lines 540-560.
2. **LOW · design** · `internal/dobbyengine/loop_test.go:44`
   The "cut pass" pid is hard-coded to `"1\n"`. If the test binary ran as pid 1, for example as the first process in a pid namespace, `spawnConfirmed` would report true and the test would fail for a reason unrelated to the resume.
   - Fix: use the sibling convention `os.Getpid()+1`.
   - Evidence: `innerrun_spawnconfirm.go:31-38`; `innerrun_test.go:592` and `:661` use `pidMarker(os.Getpid() + 1)`.
3. **NIT · design** · `internal/dobbyengine/loop_test.go:59`
   The `DriverAlive` stub is never called for a running child, since only the done arm calls it. It is dead setup that suggests it carries the "driver dead" case, when `DriverStrand` alone does.
   - Evidence: `innerrun.go:1201`; `InnerRunDeps.DriverAlive` doc, `deps.go`: "Call invokes it once the child is done".

**Tool calls**
- One grep in `internal/battenshed` and `internal/dobbyengine/loop.go` for `PairDir`, `DriverAlive` and the notice-step uses, and for the order of `drivePasses` and the Tick seam. My context lacked whether the running arm reaches `PairDir` and `DriverAlive`, and whether a pass is spawned before the Tick seam cancels the loop.

I created no throwaway repositories.
