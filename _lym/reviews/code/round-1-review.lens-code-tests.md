```yaml
lens: code-tests
outcome: reported
```

Task: review the diff's tests under the code-tests lens.

**Critical behaviours and the tests that pin them**

1. **Bisection blames the first failing commit and lands only the passing prefix.** A wrong culprit or prefix would land failing code.
   - Pinned by `TestChainBisection_FindsFirstFailingCommit` (finalize_batch_test.go, diff lines 451–491). I checked every row's gated prefixes, culprit and landable values by hand against `next` and `record`, and all are literal and correct.
   - Also pinned by `TestFinalizeQueue_BisectsAFailedBatch` (internal/loomcli/finalize_queue_integration_test.go:1884).
2. **A batch gate verdict never sorts a failure as a pass.** In order:
   - an unjudged result halts instead of blaming a run;
   - a budget-only result gives up the batch;
   - budget findings beside other failures blame a run.

   Pinned by `TestJudgeBatchGate_VerdictPerResult` (diff lines 422–449), with literal verdicts. The loomcli bisect and batch flow tests also reach it.
3. **A queued run whose owner is gone, which a pause covers, or whose task branch left its entry head is not taken.** Taking it would land stale or unwanted code.
   - Pinned by `TestMemberStands_LeavesOutEveryCause` (diff lines 299–324), which includes the empty-head row that keeps the old exact comparison.
   - Also pinned by `TestFinalizeQueue_LandsABatch/ABatchTakesAtMostItsSizeInJoinOrderAndSkipsWhoCannotJoinIt` (finalize_queue_integration_test.go:1512) and `TestFinalizeQueue_LeavesOutAMember` (:1677).
4. **The take rule puts the own run first, keeps join order, respects the size cap, skips entries with an outcome and returns a `stands` error.**
   - Pinned by `TestTakeBatchEntries_TakesStandingRunsInJoinOrder` (diff lines 326–420), with literal slugs.
   - Also pinned by the loomcli take subtest at :1512.

**Findings**

- **LOW, consistency.** At `internal/landingshed/finalize_batch_test.go`, in `TestJudgeBatchGate_VerdictPerResult` (diff lines 434–435), the rows `MemoryPressure` and `ConfigRefused` test `verifytree.Result.Unjudged`'s own OR of its flags, not `judgeBatchGate`.
  - That OR is already asserted for each flag by `internal/verifytree/verify_crash_integration_test.go:62-64` (`res.Unjudged() != wantUnjudged`).
  - The `RunnerCrash` row alone covers `judgeBatchGate`'s unjudged branch.
  - Fix: drop the two rows.
  - Evidence: `internal/verifytree/verify.go:129` and `verify_crash_integration_test.go:62-64`.

No other test the diff adds could be folded into an existing broad test. Each new table tests a rule function that no tier0 test covered before. The existing `TestMemberMayLand_LeavesOutEveryCause` judges a different rule with different inputs.

Outside this lens, for the handler: the board entry names a gap. No test runs a batch where exactly one member is left out by the judge rule at `landPrefix` while the others land. The diff's `OneRunLeftOutOthersTaken` row covers only the take stage. `TestFinalizeQueue_LeavesOutAMember` leaves out many members at once. This is a scope question for the handler.

Tool calls:
- grep of `internal/verifytree/*_test.go` for `Unjudged`/`BudgetOnly`, to find which existing test already covers the `Result` predicates. The manifest held only the integration test's two lines, without its tier and full context.

I created no throwaway repositories.
