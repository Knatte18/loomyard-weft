# Cut the narrow tests of six packages to rule tables and broad flows

The test code has outgrown the production code.
This cuts the tests of `cmd/lym`, `internal/driftengine`, `lymnet/farmserve`, `internal/orchengine`,
`internal/orchcli` and `internal/beamcli`, the way the fabric engine's tests were cut:
table tests for the rules and a few broad flows for the wiring,
with one shared rig per package in every package but `cmd/lym`.
No behaviour is meant to change.

## Figures

Test lines are `wc -l` over each package's `*_test.go`, and tests are top-level test functions other than `TestMain`.
Git calls and processes are those of the package's real-git tests.

| Package | Test lines | Tests | Git calls | Processes |
|---|---|---|---|---|
| `cmd/lym` | 11777 → 11661 | 112 → 98 | 568 → 484 | 582 → 493 |
| `internal/driftengine` | 11144 → 10875 | 48 → 41 | 0 → 0 | 0 → 0 |
| `lymnet/farmserve` | 10334 → 10369 | 94 → 91 | not measured | not measured |
| `internal/orchengine` | 8102 → 7691 | 142 → 100 | none | none |
| `internal/orchcli` | 7502 → 7204 | 80 → 71 | 883 → 514 | 885 → 516 |
| `internal/beamcli` | 8027 → 7722 | 75 → 59 | 1856 → 1235 | 1857 → 1236 |

The git call and process figures do not isolate this change.
The "before" costs were measured on an older `main` than the one the lines and test counts compare against,
and `main` has since made some git operations, such as a push, start fewer processes.
Part of each drop is therefore not this change's.

`lymnet/farmserve` ends with more test lines than before.
Its test binary measures no cost.
`internal/orchengine` has no real-git test; its measured cost reads zero.

## Design

A decision that a test could reach only through a real hub, process or loop is now an unexported pure function
with a table test, and the caller keeps its reads and effects:

- `internal/driftengine`: `backuprule.go`, the capture meta directory's backup numbering.
- `lymnet/farmserve`: `updaterules.go`, `provisionrule.go`, `rootrules.go` and `exitcodes.go`,
  covering the lease and update choice, the provision refusals, the RAM root's grant and the exit codes.
- `internal/orchcli`: `choices.go`, plus the remote-control strand name.
- `internal/beamcli`: `dobbyrules.go` and `landrules.go`.

`cmd/lym` and `internal/orchengine` only fold tests.
drift's configured-directory resolution, orchcli's parent orch strand and beamcli's root-hold reading did not move,
since each only passes on a lower package's answer.

## Deleted tests and what holds each rule

### `cmd/lym`

Each is now a row of `TestRootWiring`:
`TestDetachedChild`, `TestExitCode_HandlerFailure`, `TestExitCode_HelpPaths`, `TestExitCode_UnknownModule`,
`TestJSONHelp_Schema`, `TestOwnJSONFlags`, `TestPauseSlugOverride`, `TestPersistentPreRunE_InstallsSeams`,
`TestPersistentPreRunE_NoInfoOrWarnLoggingAheadOfSeedStencils`, `TestRootHookSuppressedUnderTest`,
`TestRootHook_NoVerboseFlagKeepsTheLevelSetAtInit`, `TestRunCommand_MarksOnlyARunsOwnVerbs`,
`TestRunDispatchesToUninitializedRepoModules`, `TestRunTenter_MountsTenterUnderLymsName`,
`TestShortcuts_FileAndRootListing`.

### `internal/driftengine`

- `TestDriftVerify_ParentAgreementCarriedWhileAsking`, `TestDriftVerify_RunAgentCapsTheParentAskByTheRunsStart`:
  `TestDriftVerify` rows.
- `TestJudgeAskLimit`: the `TestDriftVerify` cap and ask-again rows.
- `TestCaptureCurrent`, `TestFailedCaptureError`: `TestRunCapture` rows.
- `TestLoadConfig_ShippedJudgeKeys`, `TestConfigSpec_SetNestedKeys`, `TestConfigSpec_SetWholeSteps`: `TestLoadConfig`.

### `lymnet/farmserve`

- `TestSocketWithAFarm`: rows of `TestRunSession`.
- `TestAdmitNamesTheShareOrTheCauseAndWayForward`: `TestRun`'s admission, kept-off and serving-off rows;
  the rest pinned wording or re-checked farmcore's admission.
- `TestStartRunOfALeaseTheFarmNoLongerHoldsEndsWithNoResult`: `TestRun`'s unheld run start row.
- `TestASecondCallerAskingForAnUpdateWhileOneIsPendingIsRefusedAndClosedOnceItEnds`:
  `TestRun`'s release refused to the next hub and `TestBeginRefusesWhileTheFarmDrains`.
- Subtests `AKeptOffRefusalEndsTheConnectionOnceTheKeepOffIsRemoved`,
  `AnUpdateRequestOfAnotherBuildIsRefusedAndNamesTheRelease`,
  `APushWhosePluginTarDoesNotMatchTheTreeHashClosesTheConnection` and
  `APushOfTheReleaseTakenFromAnotherCallerIsClosedOnceThatUpdateEnds`: `TestRun` rows.

### `internal/orchengine`

- `TestWatcher_Triggers` rows:
  `TestWatcher_BelowThresholdNoInjection`, `TestWatcher_UnknownUsageNeverTriggers`,
  `TestWatcher_ManualRequestBelowThresholdCyclesWithoutGrace`,
  `TestWatcher_SoftTriggerFiresOnStopAndWaitingAfterSoftIdle`,
  `TestWatcher_HardTriggerFiresOnWaitingAfterIdleGrace`,
  `TestWatcher_HardTriggerKeepsIdleGraceWhenLongerThanSoftIdle`,
  `TestWatcher_SoftThresholdAtOrAboveHardNeverFires`, `TestWatcher_RequestedTriggerRecorded`,
  `TestWatcher_StaleReadingIsRereadBeforeFiring`, `TestWatcher_HardTriggerRereadBelowCapDoesNotFire`,
  `TestWatcher_RequestedCycleFiresOnSmallReadingWithoutReread`, `TestWatcher_AskEventBlocksInjection`,
  `TestWatcher_NewerEventRestartsIdleGrace`.
- `TestWatcher_CycleFlow`, with the soft request's defer and paths in `TestWatcher_Triggers`:
  `TestWatcher_AboveThresholdInjectsHandoffPersistedFirst`, `TestWatcher_HandoffCompleteClearsThenResumes`,
  `TestWatcher_ClearCycleReloadsSkillsThenPointer`, `TestWatcher_ResumeTurnEndTakesFirstPostCycleReading`,
  `TestWatcher_NoteRequestRendersTemplateFileBeforeTyping`.
- `TestWatcher_CycleFlow`:
  `TestCompact_PersistsCompactingBeforeTyping`, `TestCompact_CycleReloadsPluginsSkillsThenPointerNamingTheNote`,
  and `TestCompact_RequestedCycleClearsRequestAndCompactsAfterNote`,
  whose request mode is in `TestCycleRequest_ModeFollowsRequestNotConfig`.
- `TestWatcher_RestartFlow`:
  `TestWatcher_RestartInIdleAfterResumeTimeoutStartsNoCycle`,
  `TestWatcher_RestartLandedInjectionNoDuplicateSend`, `TestWatcher_RestartUnlandedInjectionResendsOnce`,
  `TestWatcher_RestartInClearingClearsOnceAndCountsOnce`,
  `TestWatcher_RestartInSoftHandoffResendsSoftStencil`,
  `TestWatcher_ReloadRestartRetypesOnlyTheUnconfirmedStep`, `TestWatcher_ReloadRestartAroundTheRetryStep`,
  `TestCompact_RestartRetypesOnlyOnIdleWithNoBoundary`, `TestCompact_RestartWithBoundaryReadTypesNothing`,
  `TestWatcher_UsageLimitSwitchRestartsTheOrch`, `TestWatcher_ExitedSessionRelaunchesTheOrch`,
  `TestWatcher_RefusedResumeStartsTheOrchFresh`, `TestWatcher_TentingChangeRestartsAnIdleOrch`.
- `TestWatcher_SoftDefer`:
  `TestWatcher_SoftDeferWithoutFileReturnsIdleAndBlocksNextAttempt`,
  `TestWatcher_SoftDeferTurnEndAloneNeverRequalifies`, `TestWatcher_SoftDeferAmongOtherTextDoesNotDefer`,
  `TestWatcher_SoftDeferWithHandoffWrittenProceedsToClearing`, `TestCompact_SoftCycleHonoursDefer`.
- `TestWatcher_HandoffTurnEndWithoutFileNoClear`: `TestWatcher_NoteReplyGate`.
- `TestWatcher_AskDuringHandoffAborts`: `TestWatcher_EveryAbortReturnPersistsCursor`.
- `TestWatcher_ClearCycleTypesThePointerWhenTheMarkPredatesTheBaseline`:
  a row of `TestCompact_HookDeliveredPointerIsSkippedAndAStaleMarkIsTyped`.
- `TestCompact_TimeoutHoldsSoftTrigger`, `TestCompact_TimeoutDoesNotHoldRequestedCycle`:
  rows of `TestCompact_TimeoutReturnsToIdleAndHoldsAutomaticTriggers`.
- `TestCompact_DeferTurnEndWhileCompactingChangesNothing`: a row of `TestCompact_DeferTurnEndChangesNothing`.
- `TestHubRole_ListsEverySideFileWithItsEvent`: a wording pin.

### `internal/orchcli`

- `TestOrchIntegration_Refusals`: `TestOrchInBeam`'s refusal and permission-mode rows.
- `TestCreelNoticeTags`, `TestReconcileNotifierFor`, `TestNotifyHalt_CarriesTheRunsAutonomy`:
  `TestInstallPushNotifier` rows.
- `TestOrchStrands_MatchesFullAndLegacyNames`: agentname's answer;
  `TestStart_Flow` lists a full name and `TestStart_LiveStrand` a legacy one.
- `TestPostAsProgram_PostsOnceThroughTheProgramClient`:
  `TestNotifyPrime_SignsAndPosts` and `TestPostSigned_BuildsTheClientOfTheIdentityItSignsAs`.
- `TestStart_DeadStrandRemovedBeforeStart`: `TestStart_Flow`'s resume row.
- `TestStart_FreshLaunchResetsAbandonedPhase`: `TestStart_Flow`'s fresh row.
- `TestRelaunchOrch_RestartsOverTheLiveLimitedStrand`: `TestExitRelaunch_RestartsCarryTheExitNote`,
  `TestStart_Flow`'s resume row and `TestStart_RegistersTheLaunchedOrchProcess`.
- `TestWatch_RecordsTheThresholdsOfTheConfigItLoads`: orchengine's answer.
- `TestStart_NeverAttaches`: a past finding with no kept break.

### `internal/beamcli`

- `TestCLI_EachVerbReachesItsOwnRefusal` rows:
  `TestCreate_RunsFromABeamAndReachesTheVerbsOwnRefusal`, `TestDobbyCmd_RefusesAPathItCannotPlace`,
  `TestLand_RunsFromATaskPair`, `TestStart_RefusesBeforeTheReconcile`.
- `TestHubDobbyDeps_TickFlow`:
  `TestHubDobbyDeps_TicksStartThePrimesPushersAndRunEveryModule`, `TestHubDobbyDeps_PrimeTickEnsuresRelay`,
  `TestHubDobbyDeps_WaitReminders`,
  `TestHubDobbyDeps_WaitReminderPostReachesTheSlackRelaySignedAsTheDobby`,
  `TestHubDobbyDeps_RunLinesGoOutThroughTheRelay`, `TestHubDobbyDeps_RunSettingsReadTheBoardOncePerTick`.
- `TestHubLandDeps_Flow`:
  `TestHubLandDeps_PushBeamRefusesWhileTheBeamHoldsLandings`, `TestHubLandDeps_ReadyReads`,
  `TestHubLandDeps_HeldSlugs`, `TestHubLandDeps_ParentUnmergedReadsTheUpstreamTip`,
  `TestHubLandDeps_DraftThenRecordStampsAndCommits`, `TestHubDobbyDeps_LandingSeamsOverOneRig`.
- `TestTeardownFlow`:
  `TestTearDownLeftovers_RemovesALandedACancelledAndAHaltedReviewPairAndTheirWorkspaceFolders`,
  `TestArchiveOwnerTips_CoversTheWorktreesOwnPairAndTheRunsUnderIt`,
  `TestOwnerArchiveBeforeRefusal_SkipsWhileAnAdoptCoversTheWorktree`.
- `TestBeamDescribeDeps_CarriesTheForbiddenTerms` rows:
  `TestDescribeGate_JudgesTheSpecsOneOutputFile`, `TestDescriptionFindings`.
- `TestMergeParentCarriesTheBeamsLabels`: the `TestMergeParent` rows that file a task for beam `b`.

## To check by hand

- Confirm that these `lymnet/farmserve` tests each hold their rule:
  - the runner init reaping an orphan, a subtest of `TestRunnerMode` in `runner_integration_linux_test.go`;
  - the refusal with no `go` on `PATH`, the `NoGoVersionAndNoGoOnPATH` row in `findtoolchain_test.go`;
  - a start refused while the server drains or has ended,
    `AStartIsRefusedWhileTheServerDrainsOrHasEnded` under `TestRun`.
- Kept `lymnet/farmserve` tests lost assertions; judge whether any was needed:
  - `TestOwnUserServerConfinesAPeersRun`: the status directory mode, unreadable files, system file,
    install mount, RAM root listing, capability set, writable tree and cache, toolchain run, cache owner,
    cache trim and revoked-peer removal.
  - `TestOwnUserModeRefusesAMachineThatLacksItsNeeds`: the no-subordinate-range and no-uidmap rows
    and the named remedies.
  - `TestAFarmUserServerTakesOnlyAVerifiedNewerSharedRelease`: the release of the server's own build.
  - `TestRunnerMode`: the case of a request that does not decode (exit 1, no result), which no other test holds,
    and the case of closed input ending the commands with no result.
    Its exit code and other subtests went too.
  - `TestHandoff`, `TestStartProbes`, `TestNPMLockInstallsOfflineFromTheRunsOwnCache`,
    `TestServerReusesItsRAMRoot`, `TestServerLogsToItsRAMRoot`,
    `TestTreeStoreIsMadeAnewAfterAFailedCheckoutOnceNoLeaseReliesOnIt`,
    `TestARevokedKeysHeldForwardKeepsItsPortsParked` and
    `TestServerDialsTheNextCandidateAndFollowsAMovedListener`: repeated cases and second effects.
- Kept tests elsewhere check less:
  - `TestStart_Refusals` lost its unreachable-creel, program-claim, prime-owner, anchor-change and landing-hold rows.
  - `TestStart_ResumesTheRecordedSession` no longer compares prompts to a re-render.
  - `TestUnderOwnHold` lost its prime, outside-subject and no-hold rows, now decided by `TestOrchChoices` rows.
  - `TestHubIntakeDeps_ReadsTheBoard` no longer seeds halted or paused filer runs or a done note;
    `TestDobbyRules` asserts those.
  - `TestRenderPointers_MultiLineOverrideFails` no longer requires the error to name the stencil.
  - `TestStart_EnsuresTheRunsStrandBeforeTheOrch` lost two stale-runs-strand rows.
  - `TestStart_NoStrandLaunchesAndSpawnsWatcher` no longer asserts state or envelope.
  - `TestStart_ReconcilesTheHubFirst` lost its teardown-mutation success row.
  - `TestParentOrchStrand` asserts only the member-to-beam destination.
  - `TestRunsWindowTitle_WiredFromTheWorktreeTheVerbRunsIn` no longer asserts the prime and slug titles.
  - `TestRefreshAndDistill_RequestTheirOwnMode` no longer sets the opposite configured cycle mode.
  - `TestResumeContext_PrintsHookJSONPerPhaseAndFailsWithoutMark` matches the context by substring.
  - `TestRunCapture` lost the row for an empty step dir.
- A possible existing defect, seen and left unfixed:
  `orchStrandFullName` in `internal/orchcli/start.go` addresses an unlisted beam orch strand as `<shortname>:orch`.

## Merge danger

**Door:** two-way
**Blast radius:** farmserve
