Task: challenge the F1 proposal, where autonomy reads in the `Runs` and `RunsOf` seams and in `Severe.Level` share the tick's one board reading.

**Findings**

1. **LOW** — `dobbydeps.go`, the `Runs` seam now calling `autonomy.levelInTick`.
   - The review's premise was that `Runs` and `RunsOf` run only inside a tick, after `TickStarts`. That premise is not quite true.
   - The loop calls `d.heartbeat(now, nil)` at startup (`dobbyengine/loop.go:343`) and again after a tick (`loop.go:689`). With `runs == nil`, the heartbeat calls `deps.Runs()` (`passes.go:429`).
   - At startup, `tickBoard` holds no reading, so this call reads the board and caches it. The first tick's `forget` then drops it. That is harmless.
   - The post-tick heartbeat reads levels from the tick's reading, so it can be stale by up to one tick. It only affects when a refused value is told to the orch, so I found no wrong result.
   - The `Runs` seam therefore also runs outside a tick. The `levelInTick` doc comment says "for a read that runs inside a tick", which is slightly wrong for this caller.
   - Suggested fix: reword the comment, or leave the heartbeat path on `autonomy.level`. I don't think this needs more than that.

2. **LOW** — `hubgeom/autonomy.go`, `AutonomyWithRefusalFromBoard`.
   - The signature takes a `readTasks` func, not the `tasks` slice the review proposed. This is a sound deviation: it keeps a board-read failure inside `autonomyReadFailed`, so it warns once per episode, and an empty slug still reads no board.
   - `tickBoard.readTasks` wraps the error with the slug and `autonomyWithRefusal` wraps nothing further, so the warning text is unchanged in substance. I found no breakage.

**Checked, no defect**
- `tickBoard`'s mutex covers `forget` and `readTasks`, and the whole read-and-cache runs under the lock, so a concurrent `Severe.Level` and `TickStarts` race cannot cache a torn reading.
- `levelInTick` and `readLevelInTick` still call `tellRefusal` under `runAutonomyStamps.mu`, which is separate from `tickBoard.mu`. There is no lock-order cycle.
- `stamp` is left on the per-call board read, as the review said to do unless every stamp call is shown to run inside a tick. The `Post` closures reach `stamp` from notice paths I did not trace.
- The new test rows pin `Severe.Level` keeping the old reading within a tick and reading the new value after `TickStarts`. The fixer showed the test fails with the defect in place.

Throwaway repositories created: none.

Tool calls:
- Call 1: grep of `TickStarts`, `Runs`, `RunsOf` and `Severe.Level` in `internal/dobbyengine`. My context lacked how the loop orders them.
- Call 2: `passes.go` lines 415–432 and the `listRuns` and `heartbeat` callers. My context lacked who calls `Deps.Runs` outside `tick`.
- Call 3: grep of the `heartbeat` and `tick` call sites in `internal/dobbyengine`.
- Call 4: `loop.go` lines 335–345 and 668–692. My context lacked whether the heartbeat runs inside a tick.
