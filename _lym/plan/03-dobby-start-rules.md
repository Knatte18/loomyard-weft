# Card 3 — dobby-start-rules

**Create:**
- `plan:internal/dobbyengine#firstPassFacts` -> `type firstPassFacts struct`
- `plan:internal/dobbyengine#passOutcome` -> `type passOutcome int`
- `plan:internal/dobbyengine#firstPassOutcome` -> `func firstPassOutcome(facts firstPassFacts) passOutcome`
- `plan:internal/dobbyengine#admission` -> `type admission struct`
- `plan:internal/dobbyengine#admissionOf` -> `func admissionOf(answer StartAdmission, failed bool, attempt StartState) admission`
- `plan:internal/dobbyengine#holdTransition` -> `func holdTransition(held, wasHeld bool) (opens, ends bool)`
- `plan:internal/dobbyengine#backoffWaits` -> `func backoffWaits(attempt StartState, fingerprint string, now time.Time) (reset, wait bool)`
- `plan:internal/dobbyengine#fastLaneOrder` -> `func fastLaneOrder(tasks []TaskView, lanes []string, going map[string]bool) ([]TaskView, int)`
- `plan:internal/dobbyengine#TestStartRules` -> `func TestStartRules(t *testing.T)`

**Edit:**
- `internal/dobbyengine#daemon.firstPassExited`
- `internal/dobbyengine#daemon.admitStart`
- `internal/dobbyengine#daemon.taskLimitHolds`
- `internal/dobbyengine#daemon.hubCapHolds`
- `internal/dobbyengine#daemon.fastLaneFirst`
- `internal/dobbyengine#daemon.startReady`

**Uses:**
- `internal/dobbyengine#readyToStart`
- `internal/dobbyengine#nextStartTry`
- `internal/dobbyengine/doc.go`

**Intent:**
Move the start decisions behind the start pass into pure functions (D1), in a new production file `internal/dobbyengine/startrules.go`, since `starts.go` is near the length cap.

- Refusal and backoff: `firstPassOutcome` answers claimed, covered, driver live (back off, no notice), origin wait (owe the catch-up), board push deferred (sync), or refused (back off and notice), from `firstPassFacts`.
  The facts are what `daemon.firstPassExited` reads: whether a status file exists, the exit mapped to this package's kind (covered, refused by a live driver, origin unreachable, board push deferred, other), whether the catch-up can answer, and whether the previous exit was the same.
  `backoffWaits` is the inline test of `daemon.startReady`: a fingerprint other than the attempt's resets it, and `now` before `NextTry` waits.
- Account admission: `admissionOf` answers admit, clear the wait, record the wait and log it first, or refuse with a backoff.
  `daemon.admitStart` maps a `Deps.AdmitStart` error to `failed`, so no row holds an error.
- Task limit and hub cap: `holdTransition` answers whether a hold episode opens or ends, the log-line rule `daemon.taskLimitHolds` and `daemon.hubCapHolds` share.
  `daemon.taskLimitHolds` keeps reading `proc.TaskLimit` and compares `Headroom()` itself.
- Plan-ahead stays as `countsAhead` and `startsAhead`, already pure; the pass flow covers the bound's wiring.
- Fast lane: `fastLaneOrder` puts the ready tasks of the lanes with no run going ahead of the queue, in queue order, and returns how many lead.
  `daemon.fastLaneFirst` passes the lanes from `daemon.fastLanes` and the `going` set it reads from the runs and flights.

Behaviour does not change.

`TestStartRules`, `tier0`, is one table test with one subtest per function.
Its rows carry the cases of `TestStartReady_RefusalsAndBackoff` (backoff running, entry changed, origin wait, board push deferred once and twice, a live driver, a refused start),
`TestStartReady_AccountAdmission` (admitted, refused new, refused unchanged, error),
`TestStartReady_TaskLimitHold` (hold opens, holds, ends) and `TestStartReady_FastLane` (a lane ahead, a lane with a run going stays in place).
It adds about 0.1 s to one `tier0` run.

**ImpactSummary:** six daemon methods of the start pass call new pure functions; no signature changes, no caller outside `internal/dobbyengine`.
