## Batch 01-review-and-describe-phases, attempt 1

Card 3 added the alias `ParentWait` in internal/websterengine/runplan.go so webster's tests name the type.
Card 1's tapestry-medians assertion in TestComputeTiming (darn row) was updated by the gate's fixer:
tapestry medians now hold webster, write and review; darn medians hold no webster.
The gate's fixer also splits doc-comment sentences onto one line each when lint-comments flags a comma wrap.

Reads:
- `internal/reportengine/timingspans.go` lines 29-120: the recipe phase tables, jacquardPhaseTable and loomPhases
- `internal/reportengine/timing_test.go` lines 280-358: loomRowPhases, darnRowPhases and hardenerRowPhases
- `internal/runplan/state.go` lines 102-290: ParentAnswer, BatchState, MarkTerminal and CarriedBegunAt
- `internal/websterengine/waiting.go` lines 13-30: waitsOnParent and recordWaiting
