# Move fabric's merge, takeover and discard rules into fabriccore

The rules of the merge verbs, mid-merge reads, hand-over, takeover, records integration, task patch
and task-branch discard now live in `internal/fabriccore`, as pure functions over a snapshot of plain data.
`MergeIn`, `MergeInAt`, `Merge`, `MergeContinue`, `MergeAbort`, `MergeStageResolved`, `MergeStageTracked`,
`TakeOverRun`, `HandOverTips` and `DiscardTaskBranch` run as core rules that answer phase requests and action lists.
`internal/fabricengine` keeps the git reads, locks, destructive guards, error types and mutation records.
Verbs are meant to refuse, print, write and push as before.

## Design points

- Fabric's takeover and origin status reads no longer use shed's types.
- `ReadUpstreamTakeover`, `TakeoverError` and `HandOverRequest` carry `fabriclayout.TakeoverEntry`,
  filled by the new `StatusCodec.Takeover` seam.
- `RunLocks` gains a `StatusLock` seam.
- `OriginParentRunStatus` and `OriginBattenStatus` return the record's bytes, its place and whether it was found.
  Their callers in `adoptcli` and `pairteardown` decode through shed.
  The place keeps the printed `parse <path> at <tip> in <root>` error unchanged.
- The takeover write stays a `state.WriteJSON` patch of the one takeover key.
- `TakeOverRun` and `ReadUpstreamTakeover` now refuse a process that has not installed the seams they use.
  So does a push with machine names and no status codec, before it fetches, pushes or records.
- `ErrUnmergeableState` is deleted, with `MergeIn`'s self-abort branch that returned it
  and the matching branch in `mergeresolve`.
  `MergeIn`'s branch was unreachable: it mapped the code side's conflicts alone, which are never unmappable.
- `internal/testkit/takeoverkit` is deleted; its one user marshals the status itself.

## Test changes

Across the test files of `fabricengine`, `fabriccore` and `fabriccli`, the diff adds 2649 lines and removes 2685.
Fabric's test code therefore barely shrinks; check whether more should go.

### Deleted tests, and what holds each rule

Merge verbs:

- `TestMerge_StaleTargetSyncsBeforeMerging`: `TestMerge_Snapshot`.
- `TestMerge_FetchedBehindTargetIsSyncedNotRefused`: `TestMergeSourceAndSync` and `TestMergeFlows`.
- `TestMerge_DivergedTargetRefuses`: `TestMerge_UnfetchedDivergedTargetRefuses` and `TestMergeSourceAndSync`.
- `TestMerge_ConflictSelfAborts`: `TestMergeFlows` and the conflict self-abort scenario in `fabriccli`.
- `TestMerge_BothSidesAlreadyUpToDate`, `TestMergeCrucible_DerivedAlreadyUpToDateIsReadFromTheRecord`: `TestMergeFlows`.
- The dirty-code half of `TestMerge_DirtyTargetHalts` (the rest is now `TestMerge_DirtyWeftDoesNotHalt`):
  `TestMergeFlows` and the two `PairTurningDirtyWhileWaitingForLock` tests.
- `TestMergeIn_OneSideAlreadyUpToDate_OtherMerges`: `TestMergeFlows` and `TestMerge_Snapshot`.
- `TestMergeIn_NoWeftCounterpart_NothingMutated`, the unknown-tip case of
  `TestMergeInAt_MergesTheGivenTipNotTheLocalOne`: `TestMergeFlows`.
- `TestMergeIn_Freshness_LocalBehindRemote`: `TestMergeSourceAndSync`.
- `TestMergeContinue_UnresolvedConflictsRefuse`, `TestMergeStageResolved_EmptyPathsIsNoOp`,
  `TestMergeStageTracked_NoMergeInProgressRefuses`: `TestMergeLifecycleFlows`.
- `TestMergeCrucible_ContinueRefusesAttemptThatNeverReachedBothSides`: `TestMergeLifecycleFlows`.
- `TestMergeContinue_InvisibleLandedConclude_AdoptsInsteadOfSticking`:
  `TestMergeCrucible_AbortRefusesAnAttemptWhoseConcludeLanded`, without the record-deleted check.
- `TestMergeContinue_OctopusMergeCarryingTheSource_IsNeverAdopted`,
  `TestMergeContinue_SquashConcludeLandedByHand_IsNeverAdopted`,
  `TestMergeContinue_DifferentMergeLiveAtConcludeTime_IsNeverCommitted`,
  `TestMergeCrucible_AbortRefusesOnTheRecordedConcludeSHAAlone`: `TestConcludeRules`.
- `TestMergeVerbs_ForeignMergeState_EverySideAndShapeRefuses`: the foreign-state rows of the two flow tables
  and `TestMidMerge_ForeignState_EverySideAndShape`.
- `TestMergeStageTracked_EditLandsInMergeCommitAndUntrackedIsListed`: `TestMergeLifecycle_Snapshot`.
- `TestMergeState_ResetMergeSides`: `TestMergeLifecycle_Snapshot`
  and `TestWeftGuards_AbortLeavesWeftCommitsDuringAttemptWindowIntact`.
- `TestMergeState_LandedConcludeCommit`, `TestMergeState_BothSidesAlreadyUpToDate`: `TestMergeRecord`.
- `TestMergeErrors_NewMergeGuardErrorSortsAndDeduplicates`,
  `TestMergeVocabulary_GuardReasonSetMatchesConstBlock`: `TestMergeReasons`.
- `TestMergePaths_UnifyConflictPaths`, `TestMergePaths_WeftPathVisibleAcrossSeparators`: `TestUnifyConflictPaths`.
- The `ErrUnmergeableState` rows of `TestMergeErrors_PinnedStrings` and
  `TestResolve_MergeInError_StuckWithReasonNoAbort`: the error is gone.
- `TestMergeSiblings_Dispositions/RemoveWithForce`:
  `TestMergeCrucible_RemoveRefusesAPairSomeOtherMergeIsConsuming`.
- `TestMergeSiblings_Dispositions/Cleanup`: a duplicate of the cleanup rule that skips live branches; no successor.

Hand-over, takeover, integrate, task patch and discard:

- `TestHandOverTips`: the absent-branch create row is held by `TestHandOverFlows` and the given-up-tip row;
  the refused prime tag push and dropped pause intent rows by `TestHandOverFlows` and the remaining rows.
- `TestTakeOverRun/ALocalTipOriginLacksIsArchivedAndPushedBeforeTheReset` and `TheLocalBranchesEndAtOriginsTips`:
  the first row and the parent-records-commit row.
- `TestOriginRunStatus/ReadsTheRunRecordAtTheParentsUpstreamTipWithItsTakeover`:
  `TestOriginParentRunStatus_ReadsTheTakeover` in `shedengine`.
- `TestRejectedRecordsPush_ReadsTheTakeover` moves from `fabricengine` to `shedengine`.
  Its no-upstream row stays in `TestOriginRunStatus`.
  Its former-machine-name and mismatched-mark rows are held by `TestJudgeTakeover`.
  The rows on a push naming a taken-over run with no commit of its own, and on a prime push with no entry,
  are held by `TestTakeoverSlugs`, `TestJudgeTakeover` and the remaining rows.
  The handed-over run at its land row is held by the other handed-over row.
- The marker-skip row of `TestIntegrateWeft`: `TestIntegrateRules` and the re-anchored row.
- The `TestFabric_ReadTaskPatch` skipped-untracked rows: `TestSkippedPath`.
- Four `TestFabric_MergeInOnly` history shapes (since is HEAD, fast-forward, second parent outside the parent,
  off the first-parent history): `TestJudgeMergeInOnly`.
- The no-branch and two containment cases of `TestDiscardTaskBranch`: `TestDiscardFlows`.
- Two near-duplicate rows each of `TestMergeRecord` and `TestUnifyConflictPaths`: their sibling rows.

### Added, moved or kept tests, and the rule each alone guards

Core tables:

- `TestMergeReasons`: the closed guard-reason set, its one home and its aggregation.
- `TestMergeRecord`: the record's landed, up-to-date and incomplete checks.
- `TestMergeSourceAndSync`: the source freshness pick and the upstream sync classes.
- `TestConcludeRules`: what each conclude check answers and reads next.
- `TestUnifyConflictPaths`: conflict-path mapping across separators.
- `TestMergeFlows`: refusals, verdicts, phase requests and action order of `MergeIn` and `Merge`.
- `TestMergeLifecycleFlows`: the same for continue, abort and staging.
- `TestJudgeMidMerge`: the mid-merge answers.
- `TestJudgeTakeover`: the takeover verdict per fact set.
- `TestTakeoverSlugs`: which runs' entries a prime push reads, in order.
- `TestTakeoverLockRefusal`: the held teardown lock's wording.
- `TestTakeOverFlows`: takeover refusal, step order and every retry answer of a landing.
- `TestHandOverFlows`: owed tip, parent reset, archives, notice wording, mark last and each stop.
- `TestIntegrateRules`: change classes, marker skip and conflict wording.
- `TestSkippedPath`: which untracked paths a skip entry exempts.
- `TestJudgeMergeInOnly`: the first-parent history walk.
- `TestDiscardFlows`: both discard halves' reads, action order, tag choice and verdict.

Engine tests over real repositories:

- `TestMerge_Snapshot`: phases read, end state and mutations of a merge, and a failed fetch only logged.
- `TestMergeLifecycle_Snapshot`: the same for staging, continue and abort;
  untracked code files are listed and left out of the commit.
- `TestMergeInAt_MergesTheGivenTipNotTheLocalOne`: the told tip is merged.
- `TestMerge_DirtyWeftDoesNotHalt`: an uncommitted records edit survives a merge.
- `TestMerge_UnfetchedDivergedTargetRefuses`: the post-fetch refusal.
- `TestMergeIn_Freshness_SourceOnlyRemote`: the fetch and remote-tracking read of a remote-only source.
- `TestMergeContinue_ConcludeFailureThenRetryConcludes`: a failed conclude keeps the record and a retry lands.
- `TestMergeContinue_StagedContentWithNoLiveMergeAtConcludeTime_IsNeverCommitted`:
  staged content without a live merge is never committed.
- `TestMergeCrucible_DetachedHeadRefused`: the detached-head read.
- `TestMergeCrucible_RemoveRefusesAPairSomeOtherMergeIsConsuming`: removal of a pair another merge consumes.
- `TestMergeCrucible_ConflictsIsEmptyNeverNil`: `conflicts` never marshals as null.
- `TestMergeCrucible_AbortRefusesAnAttemptWhoseConcludeLanded`:
  a landed conclude survives abort and continue adopts it.
- `TestMergeAbort_ConcludeLandingWhileWaitingForLock_RefusesInsteadOfResetting`: no reset after a lock wait.
- `TestMergeIn_RecordAppearingWhileWaitingForLock_RefusesInsteadOfOverwriting`: a live record is not overwritten.
- `TestMergeIn_StartsAreReReadUnderLock`: start SHAs are read under the lock.
- `TestMerge_ForeignStateAppearingWhileWaitingForLock_Refuses`: foreign merge state made during the wait survives.
- The two `PairTurningDirtyWhileWaitingForLock` tests: dirt made during the wait survives, one per verb.
- `TestMergeSiblings_Dispositions`: sibling verbs refuse during a live merge.
- `TestMergeSiblings_CommitRefusesForeignMergeState`: `Commit` refuses foreign merge state.
- `TestMergeStageResolved_PathNotConflictedOnEitherSide`: the error names the path.
- `TestMergeStateActive`: the records probe's readings.
- `TestMergeState_Record`: record round trip, location and invisibility to git status.
- The `TestMidMerge_*` tests: mid-merge reads on a real pair, foreign state included.
- `TestMergeErrors_PinnedStrings`, `TestMergeGuardError_WorktreeDirty`: error text and reason accessors.
- The `TestMergeVocabulary_*` tests: merge results, options, errors and reasons name neither side.
- `TestMergePaths_WeftPathVisibleUsesTheOSSeparator`: the engine passes the OS separator.
- `TestHandOverTips`: phases and facts read, and each runner's git effect.
- `TestHandOverError`: how a failed hand-over action's error is worded.
- `TestTakeOverRun`: phases and facts read, and the git effect of each takeover answer.
- `TestOriginRunStatus`: origin reads find nothing without an upstream or a record.
- `TestReturnToPreviousTransition`: giving up the last transition's code tip.
- `TestOneRepositoryPairTips_RefuseARecordsStoreThatLostItsFetchRefspecs`: the layout refusal before the settle.
- `TestIntegrateWeft`: anchor reads, re-rooting, conflict and dirtiness stops, and the marker skip.
- `TestFabric_ReadCommittedDiff`, `TestFabric_ReadTaskPatch`, `TestFabric_WorktreeTreeID`:
  committed diff contents, patch contents and hashes, and tree ids without touching the index.
- `TestFabric_MergeInOnly`: the verdict over real log and ancestry reads.
- `TestDiscardTaskBranch`: facts read, tags on origin, mutations, and a refused archive push deleting nothing.
- `TestDiscardTaskBranch_OneRepositoryHubArchivesUnderTheCodeStoresPrefix`: the one-repository archive location.
- `TestDeleteArchivedTaskBranch`: the deletion gates.

Outside fabric:

- `TestRejectedRecordsPush_ReadsTheTakeover` (`shedengine`): what a rejected push does for each takeover entry,
  mark, set-aside run and failed read.
- `TestOriginParentRunStatus_ReadsTheTakeover`: the origin read returns the record's bytes and place.
- `TestTakeOverRun_KeepsTheStatusFileBytes`: a takeover keeps the status file bytes, an undeclared key included.
- `TestTakeoverEntry_DeclaresShedsTakeoverKeys`: fabric's and shed's takeover types declare the same JSON keys.
- `TestInstallRequiredSeams`: seam adapters and each verb's refusal of an unset seam.
- The new assertions in the adopt and `pairteardown` hand-over tests: an emptied origin record's parse error
  names its path, tip and root.

## Check by hand

Four points to confirm; the code as it stands appears to handle each.

- That the hand-over seam test reaches the parent step: the first row of `TestHandOverTips`,
  in `internal/fabricengine/handover_integration_test.go`, sets `Parent` and asserts its facts, tag and reset.
- That the own-merge rule leaves a parent with nothing to reset alone:
  `handOverParent` in `internal/fabriccore/handover.go` returns early, and `TestHandOverFlows` has rows for it.
- That shed's hub tests run with hermetic git: `TestMain` in `internal/shedengine/testmain_test.go`
  now calls `gitkit.HermeticGitEnv`.
- That the takeover replay re-reads the status file: `TakeoverLandRule` in `internal/fabriccore/takeover.go`
  asks for the branch again after a replay, and `TestTakeOverFlows` has rows for it.

## Merge danger

**Door:** two-way
**Blast radius:** fabric
