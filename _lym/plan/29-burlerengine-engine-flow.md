# Card 29 — burlerengine-engine-flow

**Create:**
- `plan:internal/burlerengine#TestEngine_ReviewFixAndResume` -> `func TestEngine_ReviewFixAndResume(t *testing.T)`

**Delete:**
- `internal/burlerengine/review_test.go`
- `internal/burlerengine/fix_test.go`
- `internal/burlerengine#TestEngine_AssistSeat`
- `internal/burlerengine#TestEngine_Review_AssistedRound`
- `internal/burlerengine#TestEngine_Review_AssistantPromptFollowsItsFan`
- `internal/burlerengine#TestEngine_Review_AssistantThatDoesNotStart`
- `internal/burlerengine#TestEngine_ProbeReview_AssistantSeat`

**Extends:**
- `.scratch/test-cut-loom-plan-ledger.md`

**Uses:**
- `internal/burlerengine#TestConcludeHalf`

**After:**
- `27-burlerengine-rig`
- `28-burlerengine-conclusion-rule`

**Intent:** Cut `internal/burlerengine`'s engine tests to one flow of `Review`, `Fix` and `Resume` over the rig (D4), with the outcome decisions held by `TestConcludeHalf`'s rows and the shuttle's own classification of a session dropped (D5).

`TestEngine_ReviewFixAndResume`, in `engine_test.go`, opens with `tiergate.Require(t, 0)` and runs its cases as `t.Run` rows over the rig's `fakeShuttle`, each building its own engine:
- the seat a review and a fix build: one seat, its spec and gate, role, segment, skills, output file, model choice, timeout and round, the review-parse gate, and `ForkSubagents` only with a cluster fan; the fix half's instruction files for a single and a twill fixer;
- a review accepted with its digest the SHA-256 of the accepted bytes and its findings' `fix` keys; a fix accepted against the review's digest, and `ErrReviewChanged` on a stale one;
- probe and resume of each half: live, done and gone, the probe spec, nothing started, the refusal of a non-live and of a hand-built half, and the pending-prompt delivery with its delivery error;
- an assisted round: the assistant seat, its prompt following its fan, an assistant that does not start, and the probe of an assistant seat;
- one row per class of run error, driven through the engine so the caller's `errors.Is` classification (`review.go:278-287`, `fix.go:357-367`) is reached:
  a seat that could not be stopped, scripted through `fakeShuttle`'s `stopErr` and `stopErrGuid`, since `seatengine.ErrSeatNotStopped` comes from a failing stop;
  and, scripted through `halfScript.startErr`, a half that never started, a setup screen, a fix fan's unmet requirements with its twill refusal naming the model key and the fan key, the single fixer's `ErrRequirementsUnmet` keeping the generic wrap (today's row at `fix_test.go:315`), and any other start error.
The rows of today's outcome tables that decide over the classified facts, the gate's reason or findings, the fork audit's precedence and the not-done results, are `TestConcludeHalf`'s rows and get no flow row.
A row that only scripts the shuttle's own session outcome, died, timed out or API error, per half, goes: that classification is the shuttle's own answer (D5); one died row per half stays, since it reaches the not-done branch through the engine.

The deleted files and tests and where each goes:
- `review_test.go`: `TestEngine_Review_TableShape`, `TestEngine_Review_Outcomes`, `TestEngine_Review_DigestIsTheAcceptedBytes` and `TestEngine_ProbeReview_And_ResumeReview` become the flow's rows above, or `TestConcludeHalf`'s, or go as shuttle classification; the rig already moved its helpers.
- `fix_test.go`: `TestEngine_Fix_TableShapeAndFiles` with `checkFixTableShapeAndFiles`, `TestEngine_Fix_Outcomes` and `TestEngine_ProbeFix_And_ResumeFix`, the same way; the real-runner row over `testkit/shuttlefake.Reed` becomes a flow row.
- The five assist engine tests of `assist_test.go`: the assisted-round rows.
`assist_test.go` keeps its path and record tests.
`TestParentAsks_KeptCopiesAcrossProcesses`, its `TestMain` branch and the `tier3` smoke tests are not touched.

Each deleted test gets its ledger line in the `burlerengine` section, naming its flow row, its `TestConcludeHalf` row, or the shuttle's own answer.
Estimate: 0 seconds added to one `tier0` run, since the flow runs fewer engine rounds than the tests it replaces.

**ImpactSummary:** Twelve burlerengine engine tests and two test files become one flow; production code and other packages are untouched.
