```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code the fix changed (lens fix-code-correctness).

**LOW 1: `doc.go` and `_lym/landing/summary.md` say `start` waits for a held run lock more broadly than the code does**
- Changed text:
  - `internal/loomcli/doc.go`: "A halted run whose run lock or Go driver lock is still held is waited for the same way, until the lock is released."
  - `summary.md`, "The wait": "and for a run lock held over a non-running run to be released", now said of both verbs.
- Concrete input: a blocked run with a live driver strand, the park marker on disk and the run lock held.
- Trace: `mustSpawn` is false and `parkedLive` is true. `runDriverSpawnAndWait` takes the `driverStrandLive || driverLockHeld` branch and calls `resumeParkedDriver` while the lock is still held. The new `else if runLockHeld` branch is never reached.
- `resume` on the same layout waits, because it tests `runLockHeld` before it looks at the driver. The existing row "a run lock released during the wait lets the parked driver be woken" pins that.
- The decision record says "Both verbs wait for the park, or for a run lock on a non-running run to be released", and F6's commit-message claim rests on the same sentence.
- Either `start` should wait in this case too, with a row for it, or both texts should say that `start` waits for the run lock only when there is no live driver strand.

**LOW 2: the two new wiring tests still pass if the call site drops the helper**
- Changed text: `TestStartParkWaiter_FollowsTheNoWaitFlag` and `TestChildStartArgs_DoNotWaitForThePark`.
- If `startCmd`'s `RunE` went back to `newParkWaiter(c.parkWait, false)`, the first test would still pass.
- If the `Spawn` closure went back to a literal `exec.Command(exe, "loom", "start")`, the second would still pass.
- F3's premise names exactly those two regressions. The helpers pin flag reading and argument content, not that production uses them.
- This is the review's own proposed alternative, so it is a limit to state in the fixer-report rather than necessarily something to change.

I traced these and found no fault:
- **`refuseRestart`:** the retry strings match the old inline calls.
- **Gate re-runs:** both loops run them with the bootstrap lock released.
- **New run-lock branch:** with a dead strand or no strand, it waits, refuses, or leaves a running run alone as intended.
- **`drivingMessage`:** both callers pass the new argument.
- **`childStartArgs`:** it produces the same argument list as before.
- **New table rows:** the pause, run-lock, cancelled-sleep and corrupt-record rows each fail with their defect in place. "A run lock held over a running run is left alone" is a guard row that passes either way.

Tool calls made: none.
