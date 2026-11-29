```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the proposals the fixer carried out as proposed (F1–F6).

1. **MEDIUM**: F2. Changed text: the new `else if runLockHeld` branch in `runDriverSpawnAndWait` (`internal/loomcli/start.go`), and the sentences in `doc.go`, `docs/overview.md`, the `start` help and `summary.md` that say `start` waits for the run lock.
   - **Summary:** the proposal limited the wait to "no live strand and no driver lock", so `start` still does not wait when a live parked driver has its marker and the run lock is held.
   - **Case:** blocked run, live strand, park marker present, run lock held. `mustSpawn` is false and `parkedLive` is true, so the `driverStrandLive || driverLockHeld` branch calls `resumeParkedDriver` at once and never looks at `runLockHeld`.
   - **Contrast:** `resumeFromRunState` checks `runLockHeld` on a non-running run before it looks at the driver. `TestResumeVerb_WaitsForThePark` pins that wait in "a run lock released during the wait lets the parked driver be woken".
   - **What it contradicts:**
     - The decision record says "Both verbs wait for the park, or for a run lock on a non-running run to be released".
     - The new `doc.go` line says "A halted run whose run lock or Go driver lock is still held is waited for the same way".
     - `summary.md` says both verbs wait "for a run lock held over a non-running run to be released".
     - Commit f5802f6's message, which F6 relies on F2 to make true, says the same.
   - No `TestSpawnOrAwaitPark` row covers marker plus run lock.

2. **LOW**: F3. Changed text: `startParkWaiter` with `TestStartParkWaiter_FollowsTheNoWaitFlag`, and `childStartArgs` with `TestChildStartArgs_DoNotWaitForThePark`.
   - **Summary:** the proposed seams test the helpers, not that production uses them.
   - **Case:** if `startCmd`'s `RunE` went back to `newParkWaiter(c.parkWait, false)`, or the `Spawn` closure to `exec.Command(exe, "loom", "start")`, every new test would still pass. Those are two of the three regressions F3's summary names.
   - The review itself offered these seams, so this may be the best available without a heavier test.

No other case found:
- **F2 and batten:** the new `driver_not_parked` refusal does not reach the hard-failing spawn path at `innerrun.go:488`. That path spawns only for a missing status or a running child.
- **F1, F4, F5, F6:** I could build no breaking case from the proposals beyond item 1's effect on F6.

Tool calls:
1. `grep` of `ReadRunPulled` in `internal/pairteardown`: what the re-run act gate does on each retry was not in context.
2. `grep` of `Spawn` and `ErrChildNotParked` callers in `internal/battenshed`: not in context.
3. `sed` of the spawn error handling in `innerrun.go` and `innerrun_binaryrestep.go`: not in context.
4. `sed` of the `mustSpawn` conditions in `innerrun.go`: not in context.
