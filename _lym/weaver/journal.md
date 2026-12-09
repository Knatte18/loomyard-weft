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

## Batch 04-weaver-records-parent-waits, attempt 1

Card 4: endAttempt opens the wait in internal/weaverengine/record.go, and runBatch's resume closes it in run.go.
Card 5: reportengine's import allowlist (seam_enforcement_test.go) gained runplan, websterengine and weaverengine.
The gate's fixer reworded comments in reportengine/doc.go and timingwaits.go to one sentence per line.

Reads:
- `internal/weaverengine/record.go` lines 76-139: endAttempt, with the needs-parent verdict that sets the record waiting
- `internal/weaverengine/run.go` lines 397-455: runBatch's per-attempt loop and the resume of a waiting record
- `internal/reportengine/timingwaits.go`: wait kinds, timingWaitKinds, runWaits, readLandingWaits and readBatchWaits
- `internal/reportengine/timing.go` lines 195-354: ComputeTiming's per-row reads and selectPairRuns
- `internal/reportengine/timing_test.go` lines 55-200: landedRunWith, wantWaits and the other fixtures TestComputeTiming rows use
