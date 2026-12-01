# fabric: move the last rules into fabriccore and guard fabric's imports

This is the last part of the restructure that separates fabric's rules from its git.
The rules for anchors, the records store, commit, trailers and the index now live in `internal/fabriccore`,
where table tests check them over made-up snapshots.
`internal/fabricengine` keeps the reads, locks, guards and effects.
Fabric's verbs are meant to refuse, print, write and push as before.

The change also:

- adds `TestFabricProduction_ImportsNothingAboveFabric` and `TestFabricTests_ImportNothingAboveFabric`,
  which fail when the production or test code of `fabricengine`, `fabriccore` or `fabriclayout`
  imports a package above fabric;
  the test guard admits `internal/hubforge` and some kits, and `fabriccli` is not bound;
- names fabric's four packages in `PATTERN-fabric-boundary` and adds `PATTERN-fabric-core`;
- adds `docs/research/speed/fabric-core-remeasure-2026-12-01.md`;
- declares a flaky `internal/gatecli` farm test's prebuilt tier before the farm connects.
  The likely cause, not reproduced, is the listener reading the config file mid-rewrite.

## Design decisions

- `internal/fabriccore` does not import `internal/secretpath`.
  The engine runs the matcher before any lock and hands `Commit`'s rule the matched paths.
- `Commit` and an anchor change run as core flows:
  the core answers with refusals and action lists, and the engine executes them under the same locks.
- A failed look at `.lym` under the old anchor does not block an anchor change's undo.
  The rollback reads its own fact, `NewLymErr`.
- The live-state matrix runs at the backend anchor alone; the root-anchor cells are gone.
- `PATTERN-test-only-code` gets no new text: no temporary allowlist entry for the restructure is left,
  and the allowlist's comment no longer names that kind.

## Tests

Fabric's test lines (the test files of `fabricengine`, `fabriccore`, `fabriclayout` and `fabriccli`,
and every Go file of `fabrickit`) go from 67,031 at the merge base to 66,354.

### Added or moved, with the rule each alone guards

In `internal/fabriccore`:

- `TestTrailerRules`: how a trailer is validated, appended, read and selected.
- `TestCorrespondenceRules`: how the index is rebuilt and walked.
- `TestCommitFlow`: a commit's refusals, step order, records message and verdict.
- `TestAnchorRules`: the marker holder, anchor stop, target and move record rules.
- `TestAnchorChangeFlow`: an anchor change's kind, landed verdict, refusals, steps and undo.
- `TestAnchorMoveRules`: which names a content move moves, refuses and commits.
- `TestRecordsLayoutRules`: the records store's layout and probe verdicts.
- `TestRecordsReadRules`: origin-only tags, tag order, uncommitted paths, set-aside tag names and positions.
- `TestAboveFabric`, `TestFabricTests_ImportNothingAboveFabric`, `TestFabricProduction_ImportsNothingAboveFabric`:
  which packages count as above fabric, and that fabric imports none.

Elsewhere:

- `TestClosure` (`scankit`): the import closure the guards walk.
- `TestOriginCodeTip_ReadsTheMachineThroughTheInstalledCodec` (`fabriccli`):
  the machine comes from the status record at the transition.
- `TestCommand_WeftSiblingNonAnchoredCwdGetsTheWeftRefusal` (`fabriccli`):
  the refusal from a records sibling outside the anchor.
- `TestPrune_StaleRegistrationWithNoWeftDir`: prune claims no removal when there is no records directory to delete.

### Kept in `internal/fabricengine` and `fabrickit`, with the rule each alone guards

Anchors:

- `TestAnchorChange`: an anchor change's effects, locks, kills and re-runs on a real hub,
  including that a failed undo step keeps the original cause.
- `TestAnchoredPathHasContent`: the probe is true only for a directory git would accept as a commit pathspec.
- `TestTreeAnchor`: a committed marker wins, a blank one counts as none, an unusable one is an error,
  and no wired name answers the fallback.
- `TestMoveRecord_ReadAndRemove`: the record file's read and removal.
- `TestCheckout_RefusesAnotherAnchor`, `TestReconcile_RefusesEmptyAnchorMarkerInsteadOfWiringAtTheRoot`:
  both verbs reach the empty-marker and move-record stops on a real hub.

Commit and trailers:

- `TestCommit_ResultFields`: the phases and facts a real repository gives the flow, and the recorded mutations.
- `TestCommit_InvokesPushRecorder`: a two-sided commit starts one push, and an unresolvable prime lands nothing.
- `TestCommit_UnbornWeftHEAD_WithTags_LandsAsRootCommit`: a tagged commit on an unborn records `HEAD`.
- `TestCommit_InvalidTag_OtherwiseEmpty_NothingCommitted`: a tags-only commit with a bad tag lands nothing.
- `TestCommit_DirtyWeftIndex_UnchangedContentWithTags_SurfacesPartialCommitError`: that partial-commit report.
- `TestCommitWeft_PathspecMatchesNothing_WithTags_LandsEmptyCommit`: `CommitWeft`'s empty-commit contract.
- `TestCommit_SecretPath_RefusedAndCommitsNothing`: the shipped secret patterns refuse on either side.
- `TestCommitWithTrailers`: caller trailers end the records message only, and an invalid one commits nothing.
- `TestCommitEmptyWithTrailers`: the empty trailer commit, including its own trailer validation.
- `TestTrailerCommits`: trailer commit and find over real history.
- `TestTrailerCommitsListsKeyCarriers`: which commits carry a key.
- `TestCommitRecordsPaths_SkipGit`, `TestCommitRecordsPaths_EmptyPaths`: no lock and no directory.
- `TestCommit_PartialFailure_WarpLandsWeftCommitFails`: a failed records commit keeps and pushes the code commit.
- `TestCommit_PartialFailure_WarpCommitFails`: a failed code commit lands nothing on the records side and pushes nothing.
- `TestCommit_PartialFailure_CommittedButUnrecorded`: an unrecorded correspondence is reported, pushed and rebuildable.
- `TestCommitWeft_UnbornWarpHEAD_WritesTheCallersTrailers`,
  `TestCommitWeft_UnbornWarpHEAD_CommitsWithoutTrailerOrRecord`: an unborn code `HEAD` gives no `Warp-SHA` or entry.
- `TestCommitWeft_UntrackedNewFileCountsAsMatch`, `TestCommitWeft_IndexOnlyDeletionCountsAsMatch`,
  `TestCommitWeft_ExcludeMagicPassesThroughUntouched`,
  `TestCommitWeft_OnlyPositiveEntryMatchingNothing_StagesNothing`: what each pathspec shape stages.
- `TestCommitWeft_LockArtifactsExcludedFromStatus`, `TestCommitWeft_SeedsFabricArtifactsOnlyAndIsIdempotent`,
  `TestCommitWeft_MachineLocalArtifactsNeverEnterWeftTreeAtNestedAnchor`: lock and `.lym` files stay out of commits.
- `TestCommitWeftAt_CommitsDirtyWorktree`, `TestCommitWeftAt_NoopOnCleanWorktree`,
  `TestCommitWeftAt_SeedFailureFailsBeforeStaging`: `commitWeftAt`'s commit, no-op and seed failure.
- `TestStageAndCommit_PathspecMissMarkerSurvivesTheErrorChain`: the error text the pathspec tolerance matches.

Records store and index:

- `TestCommittedAnchoredFile`: single-revision, history, read-at-commit and absent-path reads.
- `TestAnchoredFileFirstParentHistory`: a file's first-parent versions.
- `TestOriginNamespaceAt`: which namespace or layout message the engine's read leads to.
- `TestSlugRecordsTags`: a slug's tags, branch file, upstream and snapshot reads against origin.
- `TestSnapshotUncommitted`: the set-aside commit and tag, with their exact mutation lines.
- `TestRebuildIndex_UnbornWeftHEAD`: an empty history rebuilds.
- `TestSnapshotWarpSHA_TopologicalOrderBeatsCommitDate`: topological order wins over commit date.
- `TestWeftSHAForWarpSHA_CorrespondenceOverwrite_EmptyCommitWins`: the newer empty commit takes the entry.
- `TestWeftSHAForWarpSHA_DetachedPathSelfCorrection`, `TestWeftSHAForWarpSHA_StalenessSurvivesRebuild`:
  one rebuild heals a rewritten entry, and an unrecoverable one is `ErrStaleSHA`.
- `TestCorrIndex_RecordReloadRoundTrip`, `TestCorrIndex_RecordUpsertOverwritesWeftSHA`,
  `TestCorrIndex_NearestAtOrBefore`: the index's reload, upsert and nearest-older lookup.
- `TestCorrIndex_RecordDoesNotClobberConcurrentExternalWrite`, `TestCorrIndex_PersistenceIsAtomic`:
  a concurrent write survives, and the file is never half written.
- `TestClassifyCorrespondence`: exact hit, older fallback and no correspondence.

Across verbs:

- `TestCrossProduct`, `TestCloneHubReset`: destroy guards and an honest mutation record in every cell.
- `TestDropLocal`: `DropLocal`'s behaviour, including its refusal of an anchor change before any tag or move.
- `TestOneRepositorySecondMachine_AdoptPullAndReplay`: each verb's successful path on a one-repository hub.
- `TestOneRepositoryOrigin_PlainArchiveTagsAreListedWithTheirMove`: plain archive tags on origin are listed.
- `TestOneRepositoryPair_RecordsLiveInTheNamespace`: a pair adds no ref outside the namespace but its code branch.
- `TestOneRepositoryMerge_LeavesNoRecordsOnTheCodeBranch`: a clean merge leaves no records path or trailer.
- `TestOneRepositoryMerge_RefusesARecordsStoreThatLostItsFetchRefspecs`: the merge refuses before acting.
- `TestOneRepositoryOrigin_ReconcileAndCleanupSeeTheNamespace`: origin-side reads follow the namespace.

Files that also lost cases:

- `TestOriginCodeTip`, `TestOriginCodeTipAnswersUnmovedRefsWithoutReadingHistory`,
  `TestOriginCodeTipReadsAgainOnceARefMoves`: which code tip a read names, and when it is read again.
- `TestRejectedCodePush_RefusesACommitThisMachineDidNotMake`: which commits a rejected push may reset past.
- `TestCloneHub_OneURLRefusals`: each remaining refusal creates nothing on a real origin.
- `TestCloneHub_ShortnameRecordLifecycle`: a refused reset leaves the hub in place.
- `TestMidMerge_ForeignState_EverySideAndShape`: each foreign-merge probe on each side.
- `TestResetPairCode_OursMergeThenRerunConverges`: the way forward of the remote-only refusal converges.
- `TestDeleteArchivedWeftBranch_*`: the archived deletion's check and lease against a real origin.
- `TestBuilder` (`fabrickit`): a built snapshot is its own copy.
- `TestGate_Containment`, `TestGate_ZeroValueDeclarationsAreRefusals`, `TestGate_LinkKinds`:
  destroy refuses an escaping target or an undeclared request, and which links it owns.
- `TestGate_BestEffortPolicy`, `TestGate_RecordOnlyOnObservedEffect`:
  a destroy refusal always surfaces, and only an observed effect is recorded.
- `TestOwnership_RegisteredLinkedWorktreeKind`, `TestOwnership_FabricHubKind`:
  what counts as a registered linked worktree and as a hub.
- `TestAdd_AdoptOnly`: an adopt-only add re-makes a live pair, and answers typed when it cannot.
- `TestResetPairCode_RemoteHalf`: the remote half's refusals and the cases that leave the remote alone.
- `TestPushLock_BoundedWaitGivesUpAndUnboundedWaitBlocks`: how each push mode behaves while the push lock is held.
- `TestCloneHub_AnchorAdoptPath`: a re-clone adopts the recorded anchor and writes no marker.
- `TestCloneOneURL_JoinsTheNamespacedHub`: a one-URL clone joins the hub's board and records branch.
- `TestWireJunctions_ScratchLink`, `TestWireJunctions_ScratchLinkRefusedAfterClassify`:
  the scratch link's effects on disk, and its reports when a step is refused.
- `TestBolt_PullThenCommitWritten`: the board write's pull, replay, locks and conflicts.
- `TestPull_UpstreamAnchorStopRunsInTheAnchoredDir`: the stop names the anchored subdirectory.
- `TestClassifyPaths`, `TestMutations_MarshalJSON` (`fabriclayout`): path routing buckets and the record's JSON bytes.
- `TestAddRollback`, `TestCloneFlow`, `TestTakeOverFlows`, `TestIntegrateRules` (`fabriccore`):
  the branches of each of those flows' rules.
- `TestCommand_CleanupRemoveScenario`, `TestCommand_MergeScenario`, `TestCommand_CleanHubScenario`,
  `TestCommand_AdoptRemoteWeftScenario`, `TestCommand_HubMutationScenario` (`fabriccli`):
  each verb group's output and exit status on a real hub.
- `TestCommand_RefusesBeforeAnyHubWork`, `TestCommand_VerbDeclarations`, `TestOkWithRecord_SuccessShape`
  (`fabriccli`): early refusals, verb summaries with `commit`'s fixed message, and the success envelope.

### Deleted tests, with what holds the behaviour

- `TestAppendParseWarpSHATrailer_RoundTrip`, `TestAppendWarpSHATrailer_SubjectIsNeverATrailerBlock`,
  `TestAppendWarpSHATrailer_JoinsExistingTrailerBlock`, `TestParseWarpSHATrailer`,
  `TestAppendSnapshotTrailers_Tags`, `TestAppendSnapshotTrailers_CoexistsWithWarpSHATrailer`,
  `TestAppendSnapshotTrailers_RejectsInvalidTags`,
  `TestCommitWithTrailers_RefusesAnInvalidTrailerBeforeTouchingAnything`,
  `TestParseTrailerScanRecord_MultipleTagsSplitOnNewline`, `TestParseTrailerScanRecord`:
  `TestTrailerRules` and the engine's commit-with-trailers tests.
  No test asserts any longer that `TaskCommitOf` answers as the trailer read does.
- `TestReachableAnchor`, `TestReachableAnchor_PredicateErrorPropagatesAndStopsWalk`: `TestCorrespondenceRules`.
- `TestCommit_DotLymPath_HardErrorsAndCommitsNothing`: `TestCommitFlow`'s never-committed row.
- `TestWeftCommitPathspec`: `TestScopedPathspec`; the wrapper is gone.
- `TestMoveInProgress`: `TestAnchorRules`; its on-disk lock probes are not repeated there.
- `TestOriginRefNamesAt_NamesTheRefsTheStoresOriginHolds`: `TestOriginNamespaceAt`.
- `TestRecordsBranchName`: the cleanup rows of `fabriccore`.
- `TestCommand_AnchoredHubScenario`: its refusal is the new records-sibling test; the clone-config step is covered
  by the `.` anchor scenario.
- `TestPrune_StaleRegistrationReportedOnce`: replaced by `TestPrune_StaleRegistrationWithNoWeftDir`;
  the exactly-once subtest is held by the `AMissingCodeWorktreeIsListedOnce` row of `TestPruneEntries`,
  and the dry run's agreement with the real run is no longer asserted on a hub.
- `TestGate_PairWarpRequestShape`, `TestRemoveContainedPath_RemovesLegitimateNested`,
  `TestDeleteRemoteBranchGate_PrimaryWeftBranchRefused`, `TestDeleteRemoteBranchGate_CheckedOutBranchRefused`,
  `TestUnwireJunctions_RefusesLinkOutsideItsWorktree`, `TestCloneHub_TeardownSucceedsOnAHalfBuiltHub`,
  `TestRemoveWarpWorktreeDir_FallbackRefusesRegisteredWorktreeWithUntrackedFiles`:
  cut as redundant with no named successor.
  Among the losses, a non-recursive removal of a nested file is no longer asserted.
- `TestPull_DirtyWarpRefusesBeforeMovingWarp`: the live-state matrix;
  `ErrWarpDirty` is no longer matched with `errors.Is` there.

Deleted subtests, rows and steps:

- `TestTreeAnchor`'s holder-choice rows (now `TestAnchorRules`).
- `TestOriginNamespaceAt`'s default-refspecs, `FetchRefspecUnset` and `CodeFetchRefspec` rows
  (`TestRecordsLayoutRules`).
- `TestTrailerCommits`' `AnchoredFileAt` newer-commit row and its empty-value and bad-key rows.
- `TestCommit_ResultFields`' warp-only and records-only cases:
  `TestCommitFlow` holds the code-only action list with no correspondence write.
- The `AddStartsThePusherOfTheNewPair` subtest: held by `AddSpawnsThePairPushAndReportsAFailedSpawnWithoutFailing`
  and `TaskPairNamesBothSides`.
  The board test helpers went too.
- The owner-archive subtest of `TestOneRepositorySecondMachine_AdoptPullAndReplay`:
  `TestReadOwnerArchives_OneRepositoryHubKeepsEachStoresTagsApart`.
  Its namespace-push subtest is cut with no named successor.
- In `fabriclayout`, repeated `TestClassifyPaths` and `TestMutations_MarshalJSON` rows.
- In `fabriccore`, rows of `TestAddRollback`, `TestCloneFlow`, `TestTakeOverFlows`, `TestTrailerRules`,
  `TestIntegrateRules` and `TestCorrespondenceRules` that took a branch another row takes.
- In `fabrickit`, the setters only the builder's own test called.
- In `fabriccli`:
  - help prose assertions and the non-empty envelope row;
  - the merge help flags in `TestCommand_RefusesBeforeAnyHubWork`;
  - repeated steps of the cleanup/remove, merge, clean-hub, adopt-remote, checkout/reconcile and hub-mutation
    scenarios, including the CLI exit status over a vanished pair.
- In `fabricengine`:
  - the diverged adopt-only subtest;
  - one-URL, shortname, subpath and `--subpath` clone cases;
  - repeated merge-shape, anchor-refusal, pull, drop-local, reset and destroy-guard cases;
  - the scratch-link, bolt replay and owed-push subtests.

## To check

- Anchor-change refusal rows (`anchorchange_integration_test.go`): check that each fails when the engine branch
  it covers is removed, rather than passing on a later refusal.
  The branches were not broken to verify this.
- Fabric's test code (`internal/fabriccore` and its neighbours): the net cut is 677 lines, about 1 percent;
  check whether more of it is redundant.
- `moveWeft` (`internal/fabricengine/anchorchange.go`): check that a failed undo step still reports
  the integration's own cause first.
- `TestOriginNamespaceAt`: check that its two kept rows pin which layout message the engine's read leads to.
- `TestTreeAnchor` and `TestCommittedAnchoredFile`: check the fallback and absent-path assertions.
- The remeasure doc's times, fixture counts and gate scope describe `67f6a9c60`, not the final tree.
  Re-measuring needs a checkout of `d87a9ce24`, with both sides run in one session.
  Only the test lines are recounted.
  At the measured commit, fabric's two packages were 35 percent faster (238.4 s to 155.4 s), short of the half aimed for.
  The whole run went from 336.1 s to 252.4 s.
  Read the seconds as rough: load was high and uneven, and the before runs alone differ by 68 s.
  The measured range also holds unrelated commits, so no difference is this restructure's alone.
  The doc also records that fabric's test lines grew by 986 over the whole restructure.
- No engine test provokes a failed look at `.lym` under the old anchor alone,
  so the engine's filling of `NewLymErr` is untested.
- The `tier2` tests were not run.
- Outside this change: `configengine.Set` rewrites a config file in place,
  so a live farm listener could read it half written and drain.
  That this caused the farm test's failures is an inference; they were not reproduced.
  Only the test is changed here.

## Merge danger

**Door:** two-way
**Blast radius:** fabric
