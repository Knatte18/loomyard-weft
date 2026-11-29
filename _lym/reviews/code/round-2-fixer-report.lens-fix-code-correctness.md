```yaml
lens: fix-code-correctness
outcome: reported
```

Task: fix-code-correctness check of commit 4c9b1bf3b (test cuts for F1, comment for F11).

I found no wrong result and no broken caller. The changed and added assertions each fail with their defect in place, except as below.

1. **MEDIUM**: `internal/fabricengine/mergelifecycle.go:49` has lost its only test, through the deletion of `TestMergeVerbs_ForeignMergeState_EverySideAndShapeRefuses`.
   - The line maps `case fabriccore.MergeStopForeign: err = &ErrForeignMergeState{}` for MergeContinue, MergeAbort, MergeStageResolved and MergeStageTracked.
   - The remaining engine tests that expect `ErrForeignMergeState` reach only `merge.go:147` (`mergelock_integration_test.go:262`, Merge) and `commit.go:121` (`mergesiblings`, Commit).
   - With the case removed, those four verbs return a nil error over foreign git state, and no test fails. The core verdict rows pin only the `Stop` value.
   - The commit message names the core rows and `TestMidMerge_ForeignState_EverySideAndShape` as holders, and neither reaches this mapping.
   - A fix is one lifecycle verb call, such as `MergeAbort` or `MergeContinue` over a foreign merge, added to an existing foreign-state test.

2. **MEDIUM**: `TestFabric_MergeInOnly` (`taskpatch_integration_test.go`) now asserts only the `true` verdict.
   - A `MergeInOnly` whose reader always reports a commit as coming from the parent now passes every test against the real engine. A grep found no other such caller in tests; `shedadapters` and `shedrecipe` use fakes.
   - `TestJudgeMergeInOnly/ATaskCommit`, named as the holder, takes `FromParent` as given, so it cannot see the ancestry read.
   - The commit message says this test guards "the log and ancestry reads over a real history", but the negative ancestry answer is no longer checked. That is the unsafe direction: task commits taken for merge-only.
   - A fix is to restore the task-commit assertion, for example by committing on the task branch after the first call and expecting `false`. The net line count has room (2611 added, 2664 removed).

3. **LOW**: the commit message's holders for `TestTakeOverRun/ALocalTipOriginLacksIsArchivedAndPushedBeforeTheReset` do not assert what that row alone asserted.
   - The row checked that a pair's local code commit, which origin lacks, is moved off so that HEAD equals origin's tip (the `ActionDropLocal` runner, `takeoverwrite.go:193`).
   - `WritesTheEntryOnBothRecordsBranchesAndLands` has no local commit, and the `AParentRecords...` row keeps the parent's commit.
   - The move itself is held by `TestDropLocal/"Branches ahead of origin are tagged and moved to origin's tips"`, and the action order by `TestTakeOverFlows`. Only the takeover's call into `DropLocal` is now untested on a diverged pair.

Extra tool calls:
- Grep of the foreign-probe and stop mapping, the fabriccli conflict-abort scenario and `.Source` uses: the engine mapping sites and the holder's body were not in context.
- Grep for `MergeInOnly` tests, `ActionDropLocal` and shed takeover rows: other holders were not in context.
- Grep of `ErrForeignMergeState` tests, the `mergelifecycle.go` mapping, the drop-local runner and the `TestDropLocal` rows: not in context.
- Grep for other foreign-state or `MergeInOnly` tests in the consumer packages: needed to confirm findings 1 and 2.
