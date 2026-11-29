# fabric: move the teardown rules into `internal/fabriccore`

The rules of remove, cleanup, the remote-warp sweep, prune, the owner archive, leftover judgements,
the remote teardown, pending teardown and the teardown lock now live in `internal/fabriccore`, as pure functions.
The multi-step flows answer a snapshot with a refusal, a read request or an action list;
smaller rules, such as the leftover judgements and the lock refusal, take plain facts and return a verdict or a text.
`internal/fabricengine` does the reads, takes the locks and runs the actions.
This lets each rule be tested over made-up facts, and leaves real repositories for what only git can show.

No change of behaviour is intended, and the teardown verbs keep their public signatures.
The pending-teardown record keeps its shape for `fabric status`, `fabric prune` and `batten cancel`.

## Design

- `destroy.go` keeps its containment, ownership, dirtiness and force checks at execution, against live state.
  No rule moved into it.
- The teardown child reads its own snapshot under the teardown lock.
  The parent hands it facts and the two origin-delete verdicts, never an action list.
  The in-process path reads the same snapshot at the same point.
- The core rule pushes every owed `archive/<slug>/*` tag before any delete on origin.
- A records store with no origin, or a records branch that is nowhere, skips the records steps only;
  the task branch is still deleted on origin when asked.
- In a removal outside local mode, the failed-push record clears, the held-ref drop and the housekeeping run
  before the hand-off to the child, so they stay under the teardown lock.
  A local-mode removal does the clears and the ref drop after its rule ends, and runs no housekeeping.
- The retry loop of an archive tag push stays inside one engine action.
- A failed origin read keeps its error chain, so `gitexec.IsTransportFailure` still recognises it.
- The two parent-branch hand-over rows of `TestHandOverTips` moved to `internal/pairteardown`,
  into `TestPushRun_HandsOverOnATakeover`.

## To check by hand

Open:

- `internal/fabricengine/remoteteardown.go`: no test asserts that the error `pushOwedTagsByRule` returns
  for a failed origin read keeps its transport error chain.
- `internal/fabricengine/remove_archive_integration_test.go`: the doc comment of
  `TestRemove_UnreachableOriginFailsClosed` says both worktrees and branches stay,
  while its body asserts the worktrees are gone. The comment needs correcting.
- The test code of `internal/fabriccore` and `internal/fabricengine` shrinks only slightly:
  2585 lines added and 2639 deleted.
  The destructive-check and teardown-lock integration tests were not examined body by body for deletion.
- The final integration run failed once, in `github.com/Knatte18/loomyard/internal/battencli`,
  which passed on rerun and is listed as flaky.

Behaviour and coverage worth verifying, each expected to hold:

- `internal/fabricengine/pendingteardown.go`: the gone-pair settle takes its decision from
  `fabriccore.SettleGonePair`, and `TestSettleGonePair` covers it.
- `internal/fabricengine/remove.go`: a removal reads the records tip once, after the commit.
- `internal/fabricengine/remove.go`: outside local mode, no local step runs after the hand-off to the child;
  `TestRemove_Snapshot` orders the housekeeping before the child's read.
- `internal/fabriccore/teardownchild.go`: a records store with no origin, or with no records tip,
  still lists the task branch's delete; `TestTeardownChild` has a row for each.
- `TestReadOwnerArchives` covers a tag origin's branch contains and the records side's branch name.
- `TestPrune_ProtectsDirtyWeftWorktreeUntilForced` covers prune's read of pair slugs.
- `TestRunTeardownChild_RunsTheRemoteStepsInOrderUnderTheLock` covers a refused records branch push.
- `TestRemove_ArchivesAndDeletesSiblingBranchOnlyOnOrigin` and `TestRemove_LeasedWeftDelete` cover
  `Remove`'s `RemoteSkippedReason` and `OriginArchiveTag`.
- Each removed test, the cleanup ones included, is held no more loosely by what the list below names;
  the commit messages state the cause of each removal.

## Tests deleted

Each line names what holds the rule now.

- `TestArchiveWeftTip`, `TestArchiveWeftTip_NoOriginSkips`, `TestArchiveWeftTip_UnreachableOriginErrors`:
  `TestTeardownChild`, `TestTeardownResult` and the child test's clash and broken-origin rows.
- `TestCleanup_DryRunWithRemoteDeletesNeither`, `TestCleanup_ProtectedEntryUntouchedOnRemote`,
  `TestCleanup_RemoteFalseLeavesRemoteCopyIntact`, `TestCleanup_VerdictIsIndependentOfDryRunAndForce`:
  `TestCleanupSweep`.
- `TestCleanup_PrimaryBranchSurvivesForceWhenNotCheckedOut`: `TestCleanup_ProtectsPrimaryWeftBranchAfterCheckout`.
- `TestCleanup_NoOriginDeletesAndReportsArchiveSkip`:
  `TestCleanup_NoOriginUnderApplyAndRemoteSkipsOnceReportsOnce` and `TestCleanupSweep`.
- `TestCleanupRemoteWarp_DryRunClassifiesEveryBranch`, `TestCleanupRemoteWarp_NilOpenPRHeadsRefusesEveryDeletion`,
  `TestCleanupRemoteWarp_BranchPrefixSetOverBareBranches`: `TestRemoteWarpSweep`.
- `TestReadOwnerArchives_ListsEveryPairSortedBySlugSideAndTag`: `TestOwnerArchiveRules`.
- `TestPrune_RefusesHubDirectoryItDoesNotOwn`: `TestPrune_ProtectsDirtyWeftWorktreeUntilForced`.
- `TestPrune_RefusesUnrelatedGitCloneInHub`, `TestPrune_ReportsANonWorktreeDirectoryAtAPairPath`:
  `TestPruneEntries` and the prune test above.
- `TestFailedRemoteSteps_DiscardTagPushNamesTheHubsArchiveNamespace`:
  `TestArchiveTagPushOf_NamesTheStoresDestination` and `TestFailedTeardownSteps`.
- `TestRemove_RerunAfterItsTeardownChildEndedArchivesTheLocalRecordsTip`:
  `TestTeardownChild`, `TestPendingWayForward` and the other re-run tests.
- `TestRemove_ArchivesWeftTipBeforeTeardown`, `TestRemove_RemoteTrueDeletesWeftBranchOnRemote`:
  `TestRemove_Snapshot` and `TestTeardownChild`.
- `TestRemove_ForceStillArchives`: the forced run of `TestRemove_OutOfPathspecSiblingDirtRefusesBeforeAnyMutation`.
- `TestRemove_NoOriginSkipsArchiveAndCompletes`,
  `TestRemove_NoOriginUnderRemoteReportsSkipReasonAndCompletesTeardown`: `TestRemoval`.
- `TestRemove_PendingRecordsAreCommittedAndArchivedOnce`, `TestRemove_CommitsPendingRecordsIntoArchiveTag`:
  `TestRemove_Snapshot` and `TestRemove_FinishesPairWhoseTaskWorktreeWasRemovedByHand`.
- `TestRemove_ReusesSameTipArchiveTag`: the re-run in `TestArchiveOwnerTips`.
- `TestRemove_LeavesAnOwnerArchiveTagOutOfTheTeardownArchive`: guards no rule of its own.
- `TestRemove_WithoutRemoteLeavesTaskBranchOnOrigin`, `TestRemove_RemoteFalseLeavesRemoteBranchIntact`,
  `TestRemove_KeepsOriginOnlySiblingBranchWithoutRemote`: `TestTeardownChild`, `TestTeardownResult`
  and `TestRemove_ArchivesAndDeletesSiblingBranchOnlyOnOrigin`.
- `TestRemove_SweepsAnchoredLinksOnSubpathHub`: `TestRemove_TearsDownNestedJunction` and `TestRemoveLocal`.
- `TestRemove_RefusesReservedSlugsAndLeavesThemOnDisk`:
  `TestValidateWorktreeSlug` and the reserved-slug row of `TestRemove_Snapshot`.
- `TestRemove_DirtyRefusalLeavesPairIntact`: `TestRefuseRemoval`.
- `TestRemoveRefusal_ProbeLeavesPairUntouched`:
  `TestRemove_OutOfPathspecSiblingDirtRefusesBeforeAnyMutation`.
- `TestRemove_WarpStatusProbeFailurePushesNoTag`: `TestRemove_StatusFailureNamesPathAndCommandOnce`.
- `TestRefuseDirtyWeftWorktree_AbsentIsNotARefusal`: `TestRemove_FinishesPairWithBothWorktreesGone`.

`TestFailedRemoteSteps_RecordsTagPushNamesTheStoresDestination` is renamed to
`TestArchiveTagPushOf_NamesTheStoresDestination`.
Rows were also removed from kept tests, where another row or a core table holds the rule:
`TestArchiveOwnerTips`, `TestReadOwnerArchives`, `TestRemove_ArchiveOrder`, `TestRemove_LeasedWeftDelete`,
`TestRemoveLocal`, `TestRemove_UnlandedWarpBranchIsKept`, `TestRemove_ReturnsPairNotFoundWhenNothingRemains`,
the cleanup and remote-warp tests, `TestRunTeardownChild_RunsTheRemoteStepsInOrderUnderTheLock`,
the notice tests, `TestPendingTeardowns` and `TestDetachedPush_CoveredChildExitsBeforeItsFlags`.

## Tests kept or added, and the rule each alone guards

`internal/fabriccore`:

- `TestPrimaryWeftBranch`: which branch is primary, and each refusal.
- `TestCleanupSweep`: branch classes, an orphan's steps and its job.
- `TestRemoteWarpSweep`: kept reasons and a candidate's steps.
- `TestOwnerArchiveRules`: which tips and tags count, and the order.
- `TestPruneEntries`: prune's phase, verdicts and removals.
- `TestRemoteLeftover`: leftover judgements and the order of their reads.
- `TestRefuseRemoval`: removal refusals and the reads each needs.
- `TestRemoval`: action order, job and result.
- `TestTeardownChild`: the child's walk. `TestTeardownResult`: what it reports.
- `TestFailedTeardownSteps`: failed-step wording.
- `TestPendingWayForward`: a record's way forward.
- `TestSettleGonePair`: when a record is dropped.
- `TestTeardownLockRules`: detached-push skips and lock refusals.

Removal, in `internal/fabricengine`:

- `TestRemove_Snapshot`: facts read, end state, mutations and the steps before the hand-off.
- `TestRemove_RefusesATargetThatTurnedDirtyAfterTheSnapshot`: the check at execution.
- `TestRemove_UnreachableOriginFailsClosed`: local teardown done and tag kept when the archive fails.
- `TestRemove_ArchiveOrder`: tag push retry.
- `TestAddRollback_LeavesNoArchiveTag`: a rollback archives nothing.
- `TestRemove_FinishesPairWhoseTaskWorktreeWasRemovedByHand`: record commit and trailer.
- `TestRemove_FinishesPairWithBothWorktreesGone`: a hand-removed sibling's registration.
- `TestRemove_ArchivesAndDeletesSiblingBranchOnlyOnOrigin`: an origin-only branch.
- `TestRemove_ReportsStrayPathAndFinishesBranchTeardown`: a stray path is kept.
- `TestRemove_ReturnsPairNotFoundWhenNothingRemains`: the origin read and its transport class.
- `TestRemove_RefusesForeignWorktreeWithoutDeletingIt`: ownership of the worktree.
- `TestRemove_TearsDownNestedJunction`: junction sweep at the pair's anchor.
- `TestRemove_FinishesWorktreeDirGitLeftOnDisk`,
  `TestRemove_FailsOnTaskWorktreeDirRefilledAfterItsRemovalThatCannotBeDeleted`: leftover directories.
- `TestRemoveStrayTaskPath`, `TestPairWorktreeStands_ReadsOnlyARegisteredWorktree`: those two entry points.
- `TestRemoveLocal`: local mode. `TestSnapshotUncommitted`: the set-aside snapshot.
- `TestRemove_OutOfPathspecSiblingDirtRefusesBeforeAnyMutation`: pathspec exclusion and the dirtiness probe.
- `TestCommitPendingRecords_NothingPresentCommitsNothingWithoutGit`: the no-op commit.
- `TestRemove_StatusFailureNamesPathAndCommandOnce`: error text.
- `TestRemove_LeasedWeftDelete`: the lease and the second tag.
- `TestRemove_RemoteDeletesSquashLandedTaskBranchOnOrigin`: delete of a squash-landed branch.
- `TestRemove_RemoteKeepsUnlandedTaskBranchOnOrigin`: an unlanded branch stays on origin.
- `TestDeleteTaskBranchAtTip_MovedTipFailsLease`: the task branch's lease.
- `TestRemove_UnlandedWarpBranchIsKept`: the local branch check under force.

Remote teardown, pending records and locks:

- `TestRunTeardownChild_RunsTheRemoteStepsInOrderUnderTheLock`: reads, the lock and git failures.
- `TestRunTeardownChild_SettlesThePendingRecordOnceItEnds`, `TestPendingTeardowns`: the record's life and listing.
- `TestSpawnTeardownHold`, `TestChildHold_Finish`: the process handover.
- `TestArchiveTagPushOf_NamesTheStoresDestination`: the store's layout.
- `TestRemove_PendingRecordNamesTheRerunItsCallerGave`,
  `TestDiscardTaskBranch_RerunAfterItsTeardownChildEndedArchivesTheTaskTip`: settle and re-run over git.
- `TestCommand_RemoveRemoteSettlesThePendingRecordOfAGonePair`: the settle's printed mutations.
- `TestNoticeRemoteTeardown`, `TestNoticeRemoteTeardownEnded`, `TestSyncOptionsNotifier`,
  `TestRunTeardownChild_NoticesAnUnreadableJob`: notices.
- `TestRunTeardownChild_HoldsTheLockUntilItsInputCloses`, `TestRunTeardownChild_AnswersBusyOnAHeldLock`,
  `TestTeardownChildArgs`: the child's lock and command line.
- `TestRemove_TeardownLockAgainstThePairsPush`, `TestPushPairAnchored_HeldByAPauseWithoutTheTeardownLock`,
  `TestTeardownLock_SerialisesAddDiscardAndPairPush`, `TestDetachedPush_CoveredChildExitsBeforeItsFlags`:
  interleavings.
- `TestArchiveTagPushDelays`: the retry schedule.

Prune, cleanup, owner archive and the rest:

- `TestPrune_ProtectsDirtyWeftWorktreeUntilForced`: prune's reads, force and unowned directories.
- `TestPrune_StaleRegistrationReportedOnce`: a stale registration.
- `TestCleanup_ProtectsPrimaryWeftBranchAfterCheckout`,
  `TestCleanup_RefusesWhenPrimaryWeftBranchIsUndeterminable`: reading the primary branch over git.
- `TestCleanup_PrefixSetOverBareSlugOrphan`: a bare slug.
- `TestCleanup_NeverPushedOrphanIsIdempotentOnRemote`: no remote delete record for a branch never pushed.
- `TestCleanup_RemoteFailureIsNonFatal`,
  `TestCleanup_ArchiveFailureKeepsTheLocalTagAndContinuesSweep`: remote failures.
- `TestCleanup_NoOriginUnderApplyAndRemoteSkipsOnceReportsOnce`: no origin.
- `TestCleanup_ApplyArchivesEachOrphanBeforeDeleting`: the apply flow.
- `TestCleanup_DetachedWarpHeadProtectsCheckedOutWeftBranch`: the checked-out read.
- `TestCleanupRemoteWarp_ApplyDeletesOnlyTheCandidate`: the sweep's end state.
- `TestCleanupRemoteWarp_FailedTagPushKeepsTheCandidate`: a refused tag push.
- `TestCleanupRemoteWarp_BranchPrefixSetTakesTheBareSlugsLock`: a bare slug's lock.
- `TestCleanupRemoteWarp_MovedTipKeepsTheBranchWithAnError`: a moved tip.
- `TestArchiveOwnerTips`: the tag pushed with no branch push, and reused on a re-run.
- `TestArchiveOwnerTips_ATornPairDoesNotStopTheOthers`: one failed pair does not stop the rest.
- `TestReadOwnerArchives`: the fetch, containment and branch names.
- `TestReadOwnerArchives_OneRepositoryHubKeepsEachStoresTagsApart`: the two stores' tags on one origin.
- `TestOneRepositoryPair_RecordsLiveInTheNamespace`: an origin-only branch is archived at its namespaced tip.
- `TestHandOverTips`: the git steps of a hand-over.
- `TestPushRun_HandsOverOnATakeover`: the parent merge is tagged and reset only when it alone puts the parent ahead.
- `TestErrRemoteLeftoverError_NamesTheDeleteOfTheFullOriginRef`: the leftover refusal's text.

The `destroy.go` tests (`TestDelete*`, `TestGate_*`, `TestLandedWork_*`, `TestRemoveContainedPath_*`,
`TestCreateExclusiveDir_*`, `TestReplayRequest_*`, `TestOwnedUntrackedTrackedAt_*`, `TestDirtyPathsOutside`)
are kept but were not judged for deletion, so no per-test rule is claimed for them.

## Merge danger

**Door:** two-way
**Blast radius:** fabric
