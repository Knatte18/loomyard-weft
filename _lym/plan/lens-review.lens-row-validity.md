```yaml
lens: row-validity
outcome: reported
```

Row-validity lens: whether each planned test row reaches its branch and fails when the code is wrong, and whether each new test or row is needed.

**BLOCKING — Card 4, the tests moved to `shedengine_test`.** The moved rows depend on test-only hooks and fixtures that a package outside `fabricengine` cannot reach, and the card lists no replacement.
- `SetTakeoverBeforePushHookForTest`, `PassingPauseGateForTest` and `LockFreeForTest` are declared in `internal/fabricengine/export_test.go:805`, `:1122` and `:1154` under `package fabricengine`. That file compiles only into fabricengine's own test binary.
- So the moved `TestTakeOverRun` rows cannot be built: "a pause holds the takeover outside every lock", "a rejected push replays over the old owner's transition" and "an exhausted retry returns the push error".
- The moved `TestRejectedRecordsPush_ReadsTheTakeover` rows run on `newPairFixture`, `newFailureFixture`, `recordsFixture.endEntryOnOrigin` and `requireNoFailedPush`. Those are in `internal/fabricengine/pushclasses_integration_test.go:44`, `:77`, `:125` and `:161`, also invisible from `shedengine_test`. The card names no `Create` handle for replacement fixtures or helpers.
- The same holds for `divergedPair` and `primeRunsAhead`, which card 4 deletes from fabric. The moved rows still need equivalents.
- The card must either:
  - name production-visible hooks and new fixture handles in the shed package, or
  - keep the hook-driven rows as fabric action tests over bytes, as D13 allows: a flow resting on the codec is tested in fabric "as action-kind tests over bytes and paths".

**MEDIUM — Card 6, `ATagPushOriginRefusesForThePrimesRecordsTipLeavesNoMark` deleted.** This row alone reaches `HandOverTips`' prime-records archive failure, the `ErrArchiveFailed: prime records of %s` return before the mark (`internal/fabricengine/handover.go:119-121`).
- The kept refused-tag row fails the pair's own archive instead (`handover.go:96-99`).
- The kept prime row covers only the success path.
- So one error branch is left with no row.

**MEDIUM — Card 9, `TestMergeContinue_StagedContentWithNoLiveMergeAtConcludeTime_IsNeverCommitted` deleted.** It is the only engine test that reaches the tracked-dirtiness read of `sideRecordedMergeGone`, the call to `worktreeDirty(scopeTracked, …)` at `internal/fabricengine/mergeguards.go:357`.
- The kept `DifferentMergeLive` test takes the earlier `len(heads) > 0` branch.
- A core row given made-up facts cannot show that the reader fills the dirtiness fact over git. That is the stepped read card 9 and card 10's `FieldMergeGuards` reader add, which nothing else reaches.

**MEDIUM — Card 10, `TestMergeIn_OneSideAlreadyUpToDate_OtherMerges` deleted.** The card says `TestMerge_Snapshot`'s clean row holds it, but that row runs a non-fast-forward source.
- The deleted test is the only git test of a fast-forwarded `MergeIn`: `Committed` false, no `KindMergeCommitted`, and the correspondence recorded with the weft unmoved. That is the `WarpOutcome == fast_forwarded` skip in the conclude.
- Either the seam test gains a fast-forward row, or the deletion's stated holder is wrong.

**MEDIUM — Card 10, `TestMergeIn_NoWeftCounterpart_NothingMutated` deleted.** It is held only by a core row over a made-up empty records SHA.
- The deleted test is the only one where the reader's best-effort weft resolution over git, `resolveMergeSources`' unresolved weft ref, yields an empty `WeftSource` without a refusal.
- No kept or new tier1 row reaches that reader branch.

**LOW — Card 9, `TestMergeReasons` and the side-free checks.** The test takes over the side-free checks from `TestMergeVocabulary_GuardReasonSetIsClosedAndSideFree`.
- The engine helper it needs, `assertSideFree` at `internal/fabricengine/mergevocab_test.go:188`, sits in an internal package test file and cannot be shared with `fabriccore_test`.
- The card lists no new core helper for it.
- Card 9 also leaves `TestMergeVocabulary_ErrorsAreSideFree` (`mergevocab_test.go:236-237`) iterating `pinnedMergeReasons`, which the same card deletes. Its Edit names the change only as "use the core constants", so the replacement list it iterates should be stated.

**LOW — Card 9, timing of the `TestMergeCrucible_ContinueRefusesAttemptThatNeverReachedBothSides` deletion.** The test is deleted in card 9, but `MergeContinue`'s wiring of the attempt-incomplete reason is next held by a row in card 11's `TestMergeLifecycleFlows`.
- Between the two cards, only `TestMergeRecord`'s pure check holds it.
- D5 requires the holder to arrive in the same change; the deletion belongs on card 11.

**LOW — Card 9, the deletion of `TestMerge_FetchedBehindTargetIsSyncedNotRefused`.** The card names `TestMerge_StaleTargetSyncsBeforeMerging` as its holder, calling it "the same fast-forward", but the two take different branches.
- The deleted test pins the pre-fetch guard passing a fetched, behind side: the `headAncestorOfUpstream` branch at `mergeguards.go:245-250`.
- The stale test's pre-fetch guard sees an equal side.
- The rule itself is held by `TestMergeSourceAndSync`, so only the named holder is wrong.

**LOW — Card 10, `TestMerge_Snapshot`'s row "`Merge` into a target behind its upstream".** The row repeats the kept `TestMerge_StaleTargetSyncsBeforeMerging`, the same sync and fast-forward over git. Either the row or the old test should go, per the rubric's test economy.

**LOW — Card 11, `TestMergeStageResolved_PathNotConflictedOnEitherSide` deleted.** It is held only by `NotConflictedText`'s core row.
- No engine test then shows `MergeStageResolved` returning the `fabricengine:`-prefixed error that names the path.
- `TestMergeLifecycle_Snapshot` stages only valid paths.

**LOW — Card 5, `TestNextTakeoverPush`.** The test carries a row for `TakeoverLockRefusal`'s text, which is a separate function. Per the rubric's one-test-per-behaviour rule, that row belongs in its own small table or in the rule's own test.

Tool calls:
- One grep of `mergevocab_test.go`, `mergeerrors_test.go`, the `export_test.go` hook declarations and the push fixtures, to confirm the helper dependencies and hook visibility. My context had the hooks' line numbers but not the file's package clause, nor the vocab tests' use of `pinnedMergeReasons`.
