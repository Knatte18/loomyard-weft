# fabric: move add, checkout, clone and the hub workspace into the core

The rules of add (adopt variants, anchor and parent included), checkout, clone, pair-branch reading,
junctions, the scratch link, unwire, exclude lines, name sets and the hub workspace layout
move from `internal/fabricengine` into `internal/fabriccore`.
The engine reads the facts the core asks for and runs the core's action list,
so these rules are tested over made-up snapshots instead of real repositories.
`fabricengine` also stops importing `internal/vscode`: the IDE module now builds the workspace files.

Verbs are meant to refuse, print, write and push as before in the `lym` binary.
Two things differ for a process that leaves a seam unset:

- `add` is now refused before anything, its lock file included, when the run-records paths are not installed.
- With no workspace builder installed, a regeneration writes and removes no workspace file,
  and a `--reset` clone counts the prime's editor config files as work.

## Design

- `Add`, `Checkout` and `CloneHub` run as core flows.
  Their rollbacks and the half-built hub's teardown are inverse action lists over the actions that ran.
  Destructive deletes still go through `destroy.go` with the creating call's token.
- `fabricengine.SetWorkspaceBuilder` replaces `InstallWorkspaceContent`.
  `cmd/lym/main.go` installs `ideengine.Workspace`.
  Fabric describes each file as a `fabriclayout.WorkspaceFile`, and writes the bytes the builder returns.
- The builder has a separate `Check` that runs before the hub workspace lock is taken,
  so an unreadable prime settings file keeps its `read prime settings:` message and records no lock file.
- `PATTERN-shed-driver` now says `Add` drops the run-records root the run-records seam supplies.

## Test code

Test and testkit lines across `fabricengine`, `fabriccore`, `fabriccli`, `fabriclayout` and `testkit/fabrickit`
go from 67717 to 67031.
Tests that assert on written workspace files moved to `internal/ideengine`, which grows by 632 test lines net,
and `cmd/lym` gains the binary seam test.
Over every test and testkit file the change touches, the total falls by only 6 lines.

### Deleted tests, and what holds the assertion

Add:

- `TestAdd_ExistingBranchErrorNamesRemedy`: `TestAdd_AdoptLocal`.
- `TestAdd_LiveLocalWeftAdoptsDivergedWarpFromOrigin`: the adopted-branch rollback and remote-leftover tests.
- `TestAdd_SkipPushSkipsLeftoverProbes`: the `SkipPush` row of `TestRecordsBranchLive`.
- `TestAddRollback_AdoptedWeftBranchSurvives`, `TestAddRollback_LiveWeftFromOrigin` and its rows:
  `TestAddRollback` and `TestAddRollback_KeepsARecordsBranchThatStood`.
- `TestAdd_TaskPathLeftoverKeptWhenPreflightRefuses`: `TestAddFlow`, where no stop lists the removal.
- `TestAdd_AdoptLocal`, the held-branch and held-records-branch subtests: `TestAdd_AdoptOnly`.
- `TestAdd_AdoptOnly`, the subtests for a weft branch gone everywhere, a file at the task path,
  a local branch behind origin, no origin record and a dropped tracking ref: `TestAddFlow` rows.
  Its tracked-dirt, reuse and other stop subtests are merged into the remaining ones.
- `TestAdd_AtAnchor`, the equal-anchor subtest: `TestAddPreflightRules/NewPairAnchor`.
- `TestAdd_FromParentPair`, the prime and switched-parent rows and the beam-mark subtest:
  `TestAddPreflightRules/Parent` and `TestAddFlow`.
- `TestAdd_DropsStaleTrackingRef`, the code-branch subtest: merged into "both branches deleted on origin".
- `TestRecordsBranchLive`, the row `local weft branch is live`: merged into the row with an unreadable origin.
  The no-branch-anywhere row: no named successor.

Clone and checkout:

- `TestCloneHub_AnchorGuardHardErrors` (missing directory, file as directory):
  `TestCloneFlow` `SubpathMissing` and `OtherAnchorRecorded`.
- `TestCloneHub_RejectsUnusableSubpath`, the escaping cases: the one remaining case drives the same validator.
- `TestCloneHub_DiscardWorkWithoutResetIsRefused`: `TestCloneFlow/DiscardWorkWithoutReset`.
- `TestCloneHub_FreshBindWithoutShortnameRefuses`, `TestResolveEffectiveShortname`:
  `TestCloneRules` and `TestCloneFlow` shortname rows.
- `TestCloneHub_ShortnameRecordLifecycle`, the disagreeing and one-argument reset cases:
  `TestCloneFlow/DifferingShortname` and the one-URL join.
- Only the subtests `OldOrderGuard` and `SubpathDisagreesWithRecordedAnchor`
  of the kept `TestCloneHub_ResetRefusalKeepsExistingHub`:
  `TestCloneHub_OldOrderInvocationIsRefused` and `TestCloneHub_ResetSubpathCheckReadsRecordedAnchor`.
- `TestCloneOneURL_JoinsTheNamespacedHub`: `CodeDefaultBranchOtherThanMain`, `ResetWithAMissingSubpath`
  and the work rows `UncommittedBoltChange`, `EarlierLockFileNameInTheCodeStore`,
  `IgnoredDirectoryOfAnEarlierLockFileName`, `MoreIgnoredFilesThanARefusalNames`, `CommitOnADetachedHead`
  and `TeardownStillRunning`: `TestCloneRules`, `TestCloneSingleRepo_SeedsTheNamespace` and the sibling rows.
- `TestCloneSingleRepo_FailedSeedPushLeavesNothing`: `LeftoverReplacedUnderTheSameSubpath`,
  `BoardLeaseLostWithNoRecordsBranchObserved` and `OriginHoldsAnAncestorOfTheCommittedBoard`, near-duplicates.
- `TestResetHub_AbsentPathIsANoop`: now an assertion in `TestResetHub_RemovesARealHub`.

Junctions, excludes, names, scratch link and unwire:

- `TestExcludePatternFor_AnchorsToRepoRoot`, `TestSeedGitExclude_AnchorsPattern`,
  `TestExcludeAnchoredDir_AnchorsToSubpath`, `TestExcludeLinesToStrip`: `TestExcludeLines`.
- `TestFilterHubReserved`, `TestDeployedLymPathspec_YieldsNoDuplicateLym`: `TestJunctionNameSets`.
- `TestWireJunctions_RefusesRealWarpDirectory`, `TestWireJunctions_UpgradesLymOnlyWorktreeToBoth`:
  `TestJunctionRules/Junction`.
- `TestDetectWarpPollution_RaddleNoLongerReported`: guarded a removed feature.
- `TestWireJunctions_RepairsCorruptedJunctions`, rows `extra_wrong_target` and `lym_dangling`: the other two rows.
- `TestUnseedJunctionRecords_RemovesEveryHealthyJunction`, `TestUnwireJunctions_ReportsAndClearsEveryJunction`:
  `TestUnwire_RemovesOnDiskJunctionsIncludingStale`.
- `TestUnwireJunctions_AlreadyUnwiredIsNoOp`, `TestUnwire_NeverWiredWarpIsIdempotentNoOp`:
  `TestJunctionRules/UnwireVerdict`.
- `TestUnwireJunctions_ExcludeLineFollowsTheSiblingWalk`:
  `TestExcludeLines/Strip` and `TestUnwire_LeavesSiblingWorktreeUndirtied`.
- `TestUnwire_PreservesWeftLymAndOptionalContent`: `TestUnwire_RemovesOnDiskJunctionsIncludingStale`.
- `TestUnwire_PreservesRepoWideRecords`: no unwire action touches those records.
- `TestUnwireVerbResult_HasNoGitignoreField`: guarded no behaviour.
- `TestScratchLink_SubpathAnchor`: assertions added to `TestWireJunctions_ScratchLink`.
- `TestWireJunctions_ScratchLink` and `TestReconcile_ScratchLink`, the leave-shape, failed-step,
  unwire-keeps-link and healthy-pair adoption cases: `TestJunctionRules/ScratchLink` rows,
  the wiring and unwire tests, and one remaining tracked-content case.

Pair branch:

- `TestBranchPrefixChange_PairWithNothingLeftLocally/OriginNamesThePairByWhicheverBranchItHolds`
  and the name rows of `TestPairTaskBranch_ReadsThePairItself`: `TestPairBranchFlow`.

Hub workspace:

- `TestWorkspaceContent`: `TestBuildWorkspaceFile`.
- `TestVerbsRegenerateHubWorkspace`: replaced by `TestFabricVerbsRegenerateHubWorkspace` in `ideengine`.
  Its `AddFailedByTheHookStillRegenerates` case is dropped for `TestAddRollback`,
  and its dirty-weft checkout and pre-flight refusal cases for the flow rows.
  Its `CloneHoldsTheFile` case has no successor (see the checks below).
- `TestRegenerateHubWorkspace`, no-hook tasks key and hook arguments: the builder and no-builder tests.
- Same test, relative-key warning and beam settings splicing: `TestBuildWorkspaceFile` and its warning test.
- Same test, sub-beam listing, beam-file members, missing board, unusable parent record, `MarkBeam`,
  unresolvable prime and two skip shapes: `TestHubWorkspaceLayout` and the remaining rows.
- Same test, a hook member in a beam file: nothing (see the checks below).

### Kept, moved and new tests: the rule each alone guards

Core, over made-up snapshots (`internal/fabriccore`):

- `TestAddFlow`: the order of add's reads, stops and actions, and its origin record.
- `TestAddRollback`: which inverse actions each failure lists.
- `TestAddPreflightRules`: the parent, held-branch and new-anchor answers and messages.
- `TestCheckoutFlow`: refusal order, action and inverse lists, the regeneration verdict and path lists.
- `TestCloneFlow`: clone's read order, refusals, actions and teardown.
- `TestCloneRules`: reset command, ways forward, what counts as work, shortname and anchor choice.
- `TestPairBranchFlow`: the read order and verdict for a pair's branch.
- `TestExcludeLines`, `TestJunctionNameSets`, `TestJunctionRules`: the exclude, name-set and link decisions.
- `TestHubWorkspaceLayout`: workspace folder order, naming, parent mapping and stale beam files.

Add on real hubs:

- `TestAdd_AdoptLocal`: an unmarked branch is adopted only when asked; the default branch makes a root pair.
- `TestAdd_AdoptOnly`: the reads behind re-making a pair and the engine's mapping of each stop to its error.
- `TestAdd_AtAnchor`: marker, content and wiring on disk at a new anchor, and refused anchors creating nothing.
- `TestAdd_FromParentPair`: forking reads from the parent, and its refusals leave nothing created.
- `TestAdd_RetriesOriginProbesThatFailInTransit`: which probe failures are retried.
- `TestAdd_LiveLocalWeftAgainstOrigin`: fast-forward or refusal of an adopted weft branch.
- `TestAdd_DivergedArchivedWeftLeftoverReplaced`: the archive tag and recorded delete of a replaced branch.
- `TestAdd_WeftReplaceLeaseRaceRefused`: the lease when origin moves mid-add.
- `TestAdd_WarpLeftoverRefusedAtPreflight`: a landed warp branch left on origin is refused.
- `TestAdd_DropsStaleTrackingRef`: stale tracking refs are dropped on both sides before anything is made.
- `TestRecordsBranchLive`: the weft liveness reads.
- `TestAddRollback_AdoptedWarpBranchLocalCopyDeleted`: the adopted local copy goes, origin's stays.
- `TestAddRollback_KeepsARecordsBranchThatStood`: an unpushed records commit survives rollback.
- `TestMutationRecord_AddRollbackOrdersCreationBeforeItsOwnDestruction`: rollback on disk and mutation order.
- `TestAdd_WiresJunctionsEagerly`: a successful add's reads, actions, mutations and resolving junctions.
- `TestAdd_GitFailureCarriesGitsOwnReason`: git's explanation reaches the error.
- `TestAdd_AtAnotherAnchorCommitsTheDeletionOfTheOnlyTrackedRunRecords`: the staged deletion is committed.
- `TestAdd_DropsParentRunRecords_SubpathAnchor`: the run-records drop under a subpath anchor.
- `TestAdd_TaskPathLeftover`, `TestAdd_TaskPathLeftoverDeleteFails`: which stray directory is deleted.
- `TestAdd_HoldsTheCallersLock`, `TestAdd_HubReaderBeforeWiringLeavesNoLym`, `TestAdd_WiresSlugValidation`
  (unchanged): the caller's lock, an early hub reader, slug validation.
- `TestAdd_RecordsParentBranch_SubpathAnchoredHub`: the origin record's path under a subpath anchor.
- `TestAdd_AdoptedWeftKeepsItsOriginRecord`: an adopted weft branch gets no new origin record or commit.
- `TestAdd_OriginRecordMutationEntries`: the record's write and commit entries.
- `TestAdd_SkipGitWritesRecordWithoutCommit`: no commit is claimed under `SkipGit`.
- `TestAddRollback_LeavesNoArchiveTag`: a rolled-back add archives nothing.
- `TestAddRollback_RefusesJunctionRemovalOutsideItsWorktree`: rollback refuses an escaping junction.

Clone and checkout on real repositories:

- `TestCheckout_RefusesAnotherAnchor`: the anchor, marker and move-record reads, and the fork case.
- `TestCheckout_FailureDeletesWeftBranchAdoptedFromOrigin`: rollback of an adopted branch.
- `TestCheckoutStates`: the reads behind a checkout state.
- `TestCloneHub_StrictAbortRemovesHubOnFailure`: teardown with the creation token.
- `TestCloneHub_AnchorAdoptPath`: reads, actions and mutations of an adopting clone.
- `TestCloneHub_BoltCheckoutAdoptsARemoteOnlyBoardBranch`: origin's board history is kept.
- `TestCloneHub_StaleFabricAnchorHardErrors`: the stale marker refusal and its remedy.
- `TestCloneHub_RejectsUnusableSubpath`: subpath validation precedes creation.
- `TestCloneHub_RefusesAWarpRemoteWhoseHeadNamesANonexistentBranch`: that refusal, and an empty remote still clones.
- `TestCloneHub_OneURLRefusals`, `TestCloneHub_RefusesAParentDirectoryThatIsNotThere`: refusals create nothing.
- `TestResetHub_RefusesADirectoryThatIsNotAHub`, `TestResetHub_RemovesARealHub`: what reset may remove.
- `TestCloneSingleRepo_SeedsTheNamespace`: the records namespace layout.
- `TestCloneOneURL_JoinsTheNamespacedHub`: the join, and the store reads that protect work on reset.
- `TestCloneSingleRepo_FailedSeedPushLeavesNothing`: withdrawal of a failed seed.
- `TestCloneSingleRepo_SeedPushKilledBeforeOriginsAnswer`: a killed seed push.
- `TestCloneHub_ShortnameRecordLifecycle`: the shortname record across clones.
- `TestShortnameRecord_RoundTrip`, `TestReadShortname_NotFound`: the record file's reads.
- `TestCloneHub_UnboundWeftNamesTwoArgForm`, `TestCloneHub_UnreachableWeftIsHardError`,
  `TestCloneHub_OldOrderInvocationIsRefused`: the three binding failures.
- `TestCloneHub_ResetRefusalKeepsExistingHub`, `TestCloneHub_ResetSubpathCheckReadsRecordedAnchor`:
  refusals before removal.
- `TestCloneHub_HubExistsCheckPrecedesProbeInTwoArgForm`: no probe over an existing hub.
- `TestCloneHub_EmptyWeftRemoteLeavesPrimaryBranchBorn`, `TestCloneHub_NonEmptyWeftRemoteBranchUnchanged`:
  the weft primary branch.
- `TestDeriveWarpName`, `TestCloneRepo_InvalidURLFails`: name derivation and the clone error.
- `TestCloneHub_TeardownSucceedsOnAHalfBuiltHub`: teardown before either side exists.
- `TestCloneHub_BoardStageAllCommitNeverStagesHubScratch`: the board commit omits hub scratch.
- `TestCloneHubReset`: what a `--reset` clone removes from a non-hub directory and from a real hub.
- `TestNormalizeWarpURL`, `TestWarpURLTransportIdentity`, `TestResolveEffectiveWarpURL`, `TestWarpBindingReadWrite`,
  `TestReconcile_DivergentRecordIsLeftUntouched`: the warp binding.

Junctions, excludes, pair branch and unwire on disk:

- `TestMutateGitExclude_ConcurrentMutationsPreserveExistingContent`: the exclude lock.
- `TestExcludeAnchoredDir_AlreadyIgnoredWritesNothing`: the check-ignore read.
- `TestSeedWarpExclude_SeedsWarpOnlyOnce`: the warp side alone is seeded, once.
- `TestWireJunctions_MaterialisesMissingWeftTarget`, `TestWireJunctions_RepairsCorruptedJunctions`: repair on disk.
- `TestDetectWarpPollution_LymTrackedAsRestorable`, `TestDetectWarpPollution_ScanErrorIsNonFatal`,
  `TestStatus_ReportsOptionalJunctionUnhealthy`: what status reports.
- `TestUnseedJunctionRecords_AccumulatesBeforeAbort`, `TestRemoveJunctionRecords_ContinuesPastFailure`:
  each removal loop's abort or continue.
- `TestJunctionNames_NoFallbackOnLoadFailure`, `TestConfigDirs`: config loading.
- `TestStructuralNameSets_ForAConfigNamingNeitherStructuralDirectory`: `.lym` is refused as a slug.
- The `TestDotLymJunction_*` tests: `.lym` wiring, excludes and adoption merges on disk.
- `TestWireJunctions_ScratchLink`, `TestWireJunctions_ScratchLinkRefusedAfterClassify`,
  `TestRemove_UnlinksScratchLinkBeforeWorktreeRemoval`, `TestReconcile_ScratchLink`:
  the scratch link's effects, refusals, removal and reconcile report.
- `TestUnwire_RemovesOnDiskJunctionsIncludingStale`, `TestUnwire_LeavesSiblingWorktreeUndirtied`,
  `TestUnwire_LeavesWarpBindingInPlace`: unwire's on-disk scan and what it leaves.
- `TestUnwire_PreservesUserSymlinkAtAnchor`: a hand-made symlink survives unwire.
- `TestUnwireJunctions_RefusesLinkOutsideItsWorktree`: removal refuses an escaping link.
- `TestWireJunctions_WiresEveryPassedName`: wiring and unwiring cover exactly the names passed.
- `TestWarpJunctions`, `TestWarpJunctionsHere`: the composed link and target of each junction.
- `TestHealthy_RealDirNotAJunction`: the reason reported for a real directory at `_lym`.
- `TestBranchPrefixChange_PairWithNothingLeftLocally`, `TestBranchPrefixChange_PairMadeUnderAnotherMachinesPrefix`,
  `TestPairTaskBranch_ReadsThePairItself`, `TestPairParts`, `TestTaskBranchSlugs`: the branch reads.

Hub workspace and seams:

- `TestRegenerateHubWorkspace`: described folders and titles, the lock, and no file with no builder.
- `TestHubWorkspacePathAndFolders` and the `TestWriteHubWorkspace*` tests: the path and the contained write.
- `TestFabricVerbsRegenerateHubWorkspace` (moved, `ideengine`): regeneration after add, remove (a failed one too),
  prune, checkout (its rollback too) and an anchor change, and a failed regeneration leaving the verb's result.
- `TestRegenerateHubWorkspace_WritesTheBuiltFiles` (moved): what is written, removed and recorded.
- `TestBuildWorkspaceFile`, `TestBuildWorkspaceFile_WarnsAboutRelativeSettingKeys`: each built file's content.
- `TestCloneReset_CountsTheEditorFilesAsLyms`: which editor files a reset counts as work.
- `TestRunRecordVerbs_RefuseAnUnsuppliedSeam`, `TestOneRepositoryPairTips_RefuseARecordsStoreThatLostItsFetchRefspecs`:
  the seam and refspec refusals.
- `TestWorktreeSeam_Events`: when the worktree seam fires.
- `TestWorktreeSeam_CloneAndPullVerbs` (moved to `fabriccli`): a failing real seam in clone and pull.
- `TestBinary_RunsFabricVerbsWithTheSeamsInstalled`: the built binary installs the paths and the builder.

Tests of other verbs that changed here only lost workspace-write expectations or needed the new seam.

## To check by hand

- No test asserts that a clone writes the hub workspace file listing the prime and Bolt.
  Clone one hub with the built binary and open the file.
- The refusal of a builder member named `lym.generated` now lives in `ideengine.BuildWorkspaceFile` and has no test.
  No caller can supply members any more.
- The `build workspace` error wraps are untested: no settings state fails a build that passed `Check`.
- The dropped `TestPairTaskBranch_ReadsThePairItself` rows leave some engine reads
  (a detached task worktree, a lone records worktree, local-only bare branches)
  checked by `TestPairBranchFlow` over made-up facts, apart from what `TestPairParts` reaches on a real repository.
- Several on-disk assertions are now core rows only, such as branch tips after an add rollback
  and a stray file surviving a refused add.
- Nothing here was run on Windows.

## Merge danger

**Door:** two-way
**Blast radius:** fabric
