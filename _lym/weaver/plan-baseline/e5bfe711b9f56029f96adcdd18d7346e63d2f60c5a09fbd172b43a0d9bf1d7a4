# Card 3 — dobby-start-rules

**Create:**
- `plan:internal/dobbyengine#firstPassFacts` -> `type firstPassFacts struct`
- `plan:internal/dobbyengine#passOutcome` -> `type passOutcome int`
- `plan:internal/dobbyengine#firstPassOutcome` -> `func firstPassOutcome(facts firstPassFacts) passOutcome`
- `plan:internal/dobbyengine#admission` -> `type admission struct`
- `plan:internal/dobbyengine#admissionOf` -> `func admissionOf(answer StartAdmission, failed bool, attempt StartState) admission`
- `plan:internal/dobbyengine#holdTransition` -> `func holdTransition(held, wasHeld bool) (opens, ends bool)`
- `plan:internal/dobbyengine#backoffWaits` -> `func backoffWaits(attempt StartState, fingerprint string, now time.Time) (reset, wait bool)`
- `plan:internal/dobbyengine#fastLaneOrder` -> `func fastLaneOrder(tasks []TaskView, lanes []string, worktree string) ([]TaskView, int)`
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

- Refusal and backoff: `firstPassOutcome` answers claimed, covered, driver live (back off, no notice), origin wait, board push deferred, success, or refused (back off and notice), from `firstPassFacts`.
  The facts are the side-effect-free ones only: claimed (`StatusExists`, a read error mapped to true) and the exit mapped to this package's kind (covered, refused by a live driver, origin unreachable, board push deferred, success, other).
  `daemon.firstPassExited` keeps calling `oweCatchUpForStart` only for the origin-wait answer and `syncBoardForStart` only for the board-push answer,
  and on a false result goes on to the refusal, as `starts.go:752-809` does.
  The `originStops` forgetting and the `BoardSynced` reset stay in the method ahead of the call.
  `backoffWaits` is the inline test of `daemon.startReady`: it resets when the attempt's `EntryFingerprint` is non-empty and differs from the task's,
  and `now` before the `NextTry` of the attempt it goes on with waits.
- Account admission: `admissionOf` answers admit, clear the wait, record the wait and log it first, or refuse with a backoff.
  `daemon.admitStart` maps a `Deps.AdmitStart` error to `failed`, so no row holds an error.
- Task limit and hub cap: `holdTransition` answers whether a hold episode opens or ends, the log-line rule `daemon.taskLimitHolds` and `daemon.hubCapHolds` share.
  `daemon.taskLimitHolds` keeps reading `proc.TaskLimit` and compares `Headroom()` itself.
- Plan-ahead stays as `countsAhead` and `startsAhead`, already pure; the pass flow covers the bound's wiring.
- Fast lane: `fastLaneOrder` is the loop of `daemon.fastLaneFirst` over the lanes and `readyToStart(task, worktree, false)`:
  it puts the ready tasks of the lanes ahead of the queue, in queue order, and returns how many lead.
  `daemon.fastLaneFirst` passes `d.fastLanes(tasks)` and `d.geom.WorktreeName`.
  `daemon.startReady` keeps its per-candidate `projectRunGoing` check unchanged, since that check sees the flights started earlier in the same tick.

Behaviour does not change.

`TestStartRules`, `tier0`, is one table test with one subtest per function.
Its rows carry the cases of `TestStartReady_RefusalsAndBackoff` (backoff running, entry changed, an attempt with no fingerprint is not reset, and one row per `firstPassOutcome` answer),
`TestStartReady_AccountAdmission` (admitted, refused new, refused unchanged, error),
`TestStartReady_TaskLimitHold` (hold opens, holds, ends) and `TestStartReady_FastLane` (rows over lanes and readiness).
The origin-wait and board-push fallthroughs to a refusal and the project with a run going stay with the pass flow of card 8.
It adds about 0.1 s to one `tier0` run.

**ImpactSummary:** six daemon methods of the start pass call new pure functions; no signature changes, no caller outside `internal/dobbyengine`.
