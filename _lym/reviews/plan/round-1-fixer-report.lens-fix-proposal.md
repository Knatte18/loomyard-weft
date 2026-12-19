```yaml
lens: fix-proposal
outcome: reported
```

Task: fix-proposal lens, challenging the review's proposals as carried into the plan.

**LOW**: `06-root-gated-flow.md`, "Finished run" bullet (from F1's proposal). The bullet omits the turn end the seeded run needs to be harvested at a turn boundary.
- The bullet seeds only an outcome of running, a live strand and the output files.
- With no events file, `pollEventsTick` goes to `expiredTurnEnd`, which returns at once on an empty waiting list (`wait.go:1023-1024`).
- A live strand makes `checkLivenessTick` return Done for existing files only when the session is gone (`wait.go:1509-1513`). The seeded record has `started` false, so the attach falls into the startup probe.
- It then ends only when the startup window or the run deadline expires and the file check turns that into Done (`wait.go:1531`, `classifyStartupWindow`; `wait.go:490-494`). That path skips the gated turn boundary the flow is meant to drive.
- The existing attach-and-gate test seeds `STOP:done` into the run dir's events file (`gate_test.go:980`). The bullet should say the same.
- I did not check which clock `newFixture` uses, so I don't know whether the wait also costs real time.

I found no breaking case in the F2 to F5 proposals.

Tool calls (all on `internal/shuttleengine/wait.go`; my context lacked the wait loop):
1. Grep for the file-contract check sites and the `Wait` entry points.
2. Read lines 285-544, the `Wait` loop.
3. Read lines 1474-1553, `checkLivenessTick`.
4. Read lines 1014-1123, `pollEventsTick`.

I created no throwaway repositories.
