# Card 21 — loomrecipe-shed-flows

**Create:**
- `plan:internal/loomrecipe#TestSequenceFlow` -> `func TestSequenceFlow(t *testing.T)`
- `plan:internal/loomrecipe#TestResumeFlow` -> `func TestResumeFlow(t *testing.T)`
- `plan:internal/loomrecipe#TestEscalationAndReviewBudgetFlow` -> `func TestEscalationAndReviewBudgetFlow(t *testing.T)`

**Delete:**
- `internal/loomrecipe/reviewbudget_test.go`
- `internal/loomrecipe#TestSequence_FullRunBlocksAtPRReview`
- `internal/loomrecipe#TestSequence_DiscussedEntryPassesOverMotif`
- `internal/loomrecipe#TestSequence_PlanSplitRunsThePartsRows`
- `internal/loomrecipe#TestResume_DoesNotRestartAtRowOne`
- `internal/loomrecipe#TestResume_CrashRecoveryRecallsUnconditionally`
- `internal/loomrecipe#TestResume_PauseStopsAtBoundaryAndClearsFlag`
- `internal/loomrecipe#TestBounceRouting_StuckContinuesAtDeclaredTarget`
- `internal/loomrecipe#TestBounceRouting_EmptyTargetBlocksInstead`
- `internal/loomrecipe#TestBounceRouting_BudgetExhaustionBlocks`
- `internal/loomrecipe#TestEscalation_RuleContinuesOneRoundThenHardCapThenAccept`
- `internal/loomrecipe#TestEscalation_DarnPerchRuleContinuesThenHardCapAcceptReachesDescribe`
- `internal/loomrecipe#TestEscalation_PerchBudgetOneWithAutoAccept`

**Edit:**
- `docs/research/no-fake-other-modules/loom-landing.md`

**Extends:**
- `.scratch/test-cut-loom-plan-ledger.md`

**Uses:**
- `internal/loomrecipe#buildSequenceFixture`
- `internal/loomrecipe#setBudgets`
- `internal/loomrecipe#budgetsOf`
- `internal/loomrecipe#wantSequenceOrder`

**After:**
- `18-loomrecipe-rig`

**Intent:** Cut the tests that drive the real shed over the rig to three flows (D4), each asserting routes the recipe's own rows and settings produce.
Each flow opens with `tiergate.Require(t, 0)`, calls `t.Parallel()`, and runs its cases as rows, each over a fresh `buildSequenceFixture`.

- `TestSequenceFlow`, in `sequence_test.go`: a full tapestry run walks `wantSequenceOrder` and blocks at PR-Review on its Stuck verdict with the plan approved;
  a discussed entry passes over the Motif block; the plan-split flag runs the parts rows.
  From `TestSequence_FullRunBlocksAtPRReview`, `TestSequence_DiscussedEntryPassesOverMotif` and `TestSequence_PlanSplitRunsThePartsRows`; `plansplit_test.go` keeps `TestPlanSplitRows`.
- `TestResumeFlow`, in `resume_test.go`: a resumed run re-calls the recipe's Weave row instead of restarting at its first row, Preflight; a crash resume recalls the row the recipe planted (D4).
  From `TestResume_DoesNotRestartAtRowOne` and `TestResume_CrashRecoveryRecallsUnconditionally`.
  `TestResume_DiscussionWriteRespawnsRatherThanReportDoneOffFileExistence` and `TestResume_LiveMatchingRunAttachesInsteadOfRespawning` are not folded:
  they assert a producer's respawn and attach, not a route the recipe's rows decide, so card 22 judges them by the report and D5's lower-package rule.
- `TestEscalationAndReviewBudgetFlow`, in `escalation_test.go`: a Stuck Discussion-Bouncer goes on at its declared target, Discussion-Burler-Review;
  a Stuck Webster, whose row declares no `on_stuck`, blocks the run; a spent Bouncer budget blocks after `MaxBounces`+1 Stuck entries;
  a spent budget continues one round, escalates at the hard cap and settles on an accept, for the tapestry perch, the darn perch and a perch budget of one with auto-accept;
  a zero budget settles at once; the review budget reaches the rows through `New`; a negative budget is refused.
  From the three `TestBounceRouting_*` tests, the three `TestEscalation_*` tests, and `reviewbudget_test.go`'s three tests.

`TestResume_PauseStopsAtBoundaryAndClearsFlag` is dropped with no row: the pause check and flag clearing are `shedengine`'s generic mechanics, and the recipe only names a row to plant (D5).
`reviewbudget_test.go` is deleted whole; its tests, `TestReviewBudget_AppliedByNewAndRouting`, `TestZeroBudget_BouncerSettlesAtOnce` and `TestReviewBudget_NegativeRefused`, are rows of the escalation flow.
The rig holds its `setBudgets`, `budgetsOf` and `loomReviewSegments`;
its `assertReviewBudget` and `builtProducer` move into `escalation_test.go` where the budget rows use them, and are deleted otherwise.
A helper of a deleted test that the flows still use, such as `countingProducer`, stays in the file of the flow that uses it.
`docs/research/no-fake-other-modules/loom-landing.md`'s `## loomrecipe` row naming `reviewbudget_test.go` among the shed users names the flow files, its verdict kept (D8).
The dated reports under `docs/research/loom/plan-split/` that name `TestResume_CrashRecoveryRecallsUnconditionally` and `reviewbudget_test.go` stay as they are.

Each deleted test gets its ledger line in the `loomrecipe` section, naming its flow row, and the pause test naming `shedengine`'s own answer.
Estimate: 0 seconds added to one `tier0` run; the rows build the fixtures the deleted tests built, less the pause test's.

**ImpactSummary:** Thirteen loomrecipe shed tests and one test file become three flows; production code is untouched and one inventory row follows the files.
