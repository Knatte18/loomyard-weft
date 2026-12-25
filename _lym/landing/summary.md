# Rename the autonomy levels halts and full to off and on

The autonomy modes now have one set of names in code, config, messages and docs:

- **auto off** (`beam.autonomy: off`), before `halts`.
- **auto on** (`beam.autonomy: on`), before `full`.
- **full auto**: auto on while the operator is away.
  It is not a stored value; it follows from the level and the away mark.

The status bar button already said auto, while the config said `halts` and `full`,
and "full auto" suggested a mode that never asks the operator, even one who is present.
What each level does is unchanged.
The rename covers `beam.autonomy`, the `beam.autonomy_cells` names such as `cancel@on`, `run_settings`,
verb input and output, the Go identifiers in `internal/stopclass` and its callers,
the autonomy table's columns, the orch role, the stencils, the glossaries and the docs.

## Stored config

- `halts` and `full` still read as `off` and `on`, in values, in cell names, in stamped records
  and in a click from a status bar not yet redrawn (`stopclass.RenamedLevel`).
- The config reconcile rewrites them in the hub's `beam.yaml` and run profiles, board entries' `run_settings`,
  and each worktree's own and local `beam.yaml`, the prime's local file included.
- A `--set` or `--unset` of an autonomy cell reconciles the hub and the worktree first,
  and is refused when the reconcile cannot reach them.

**Old `@off` cells.**
An earlier level also called `off` is gone, and its stored cells must not come back as cells of the new `off`.
A tracked marker, `reinterpreted-beam-autonomy-off-on`, beside a `beam.yaml` tells the two apart:

- Without the marker, an `@off` cell is the earlier level's: no reader counts it, and the reconcile drops it.
- With the marker, it is a cell of the new `off`.
- The reconcile writes the marker on the board first, then on each worktree except the prime,
  in the same commit as that worktree's rewritten cells.
- A config editor save that adds an `@off` cell to an unmarked file, or changes its verdict, is refused.

A marked file holding one cell under both its old and new name counts the new name.
An unmarked file holding both `@full` and `@on` counts the stricter verdict of the two,
while of `@halts` and `@off` only `@halts` counts.

**Old `off` values.**
A plain `beam.autonomy: off` left over from the earlier level now reads as the new `off`, the same as `halts`.
That gives the orch the start queue's moves and the per-worktree, `run_settings` and capacity keys,
which the earlier `off` left to the operator.
The reconcile flags such a value where it applies the move to two levels.
`unattended`, `false` and `true` are still refused where a layer is read.

## To check by hand

- Saving an `@off` cell through the config editor in a worktree with no board:
  `refuseUncarriedOffCells` in `internal/configcli/hubwide.go` lets the save pass there, and no test reaches that case.
  Confirm that the cell cannot be lost silently.

## Tests not run

These added or edited tests have not been run.
Some of them skip themselves, while the package still passes, unless `LYM_TEST_TIER` selects them:

```sh
export LYM_TEST_TIER=0-1
go test ./internal/autonomyengine -run '^(TestModule_CarriesTheBoardPathWithAutoOn|TestModule_OffersTheReleasableDraftTasksToTheOrchWithAutoOn)$'
go test ./internal/battencli -run '^(TestBeamFlow_GuardForksAndLandingPrerequisitesHoldOverADirtyPrime|TestBeamFlow_ParentsVerbsAndNoticesFollowTheBeam)$'
go test ./internal/beamcli -run '^(TestAutonomyLevelNamed_TakesTheTwoLevelsAndTheirFormerNames|TestAutonomyView_CarriesTheResolvedCells|TestOverviewAutonomyTable_MatchesTheRenderer|TestDobbyGateHolders|TestDobbyStatus_ShowsTheIdentityRefusal|TestHubDobbyDeps_ABeamWithNoOwnerOfItsOwnIsUnderARootAdopt|TestHubDobbyDeps_PrimeTidyShuttle|TestHubDobbyDeps_PushSummaryBeamCatchUpWaitsReadLiveBeamDobbies|TestHubDobbyDeps_PushSummaryRefusedReadsThePrimeCodeRecord|TestHubDobbyDeps_PushSummaryWaitsReadBattenAndPairRecords|TestHubDobbyDeps_TickFlow|TestHubIntakeDeps_ReadsTheBoard|TestWireDobby_StaleStampReconcilesTheHubBase)$'
go test ./internal/boardcli -run '^(TestJudgeRunSettingsCaller|TestTriageStart)$'
go test ./internal/boardengine -run '^(TestApplyPatch|TestCheckAccount|TestNewTask|TestNewTask_PlainProjectRunSettings|TestRenderToDisk_ReadsTheInstalledBeamModes|TestRenderToDisk_ShowsTheAccounts|TestRenderToDisk_ShowsTheHubSettingsRows|TestShortNameOrSlug)$'
go test ./internal/configreg -run '^(TestFingerprint|TestKeyListWayForward|TestLayerRunSettings|TestLookup|TestLookup_BatcherChecksEveryProfile|TestLookup_BeamCarriesThePullRequestModesReinterpretationAfterThePerTaskOne|TestLookup_GateCarriesTheOwnScopeReinterpretationAfterTheRetiredCopiesOne|TestLookup_ProfilesMovesTheJacquardBlocksLast|TestModules_EveryTemplateKeyClassified|TestModules_LocalLayerRefusals|TestModules_RowsRegisterTheirReinterpretation|TestModules_SeedOnlyAndHubWideFlags|TestMoveSettings|TestNames|TestPrepareRunSettings|TestProfilesCheckLoad|TestTemplate)$'
go test ./internal/configsync -run '^(TestDecideHubBaseFile_ProfilesStillLoadAfterARecipesBlocksDrop|TestDecideHubBaseFile_PrunesUnknownKeysOnlyWhenAsked|TestDecideHubBaseFile_SeedOnlyFileFollowsItsTemplate|TestDecideHubBaseFile_SeedsFromHubPrimeOrTemplate|TestPrimeSeedError|TestReconcileAll|TestReconcileAll_HubWideModuleHasNoWorktreeResult|TestReconcileAll_Idempotent|TestReconcileAll_MovesAcrossModules|TestReconcileAll_SparseLayers|TestReconcileHubWideAt_MovesAcrossModules|TestReconcileHubWideAt_WritesOnlyOnApply|TestReconcile_FailureNamesItsFile)$'
go test ./internal/creelcli -run '^(TestCreelCLI|TestHubDirectoryRecordsRepository)$'
go test ./internal/driftengine -run '^(TestCarryJudgeAskParentDefault|TestDropJudgeAskParentFalse|TestDropProfileJudgeAskParentFalse|TestDropRunSettingsJudgeAskParentFalse|TestDropSkipFileArguments|TestJudgeSnapshot)$'
go test ./internal/landingshed -run '^(TestNamedConfigKeys)$'
go test ./internal/loomcli -run '^(TestNoticeFamily_OverAPairHub|TestWiring_RunAutonomyLeavesTheRunsKeysToTheirLayersOverABeamAndItsTask)$'
go test ./internal/orchcli -run '^(TestOrchChoices|TestInstallPushNotifier)$'
go test ./internal/orchroute -run '^(TestRunPostReceiver)$'
go test ./internal/reedcli -run '^(TestAutonomyStateWords_TellEachLevel|TestRunBarPush_PushesOnItsCadenceAndAtOnceOnASignal)$'
go test ./internal/reedengine -run '^(TestBarStatePushes_SetOnlyTheFieldsThatChanged|TestPaneBinPrelude_ComposesPrependThenExport|TestStatusFormatToggles_TogglesFollowTheFollowButton)$'
go test ./internal/relayengine -run '^(TestDisposition_ByKindAndLevel|TestRelay_AnswersAQuestionAtEveryLevel|TestRelay_ChaseLeavesAStandingStallOpen|TestRelay_DropsAForwardWhoseRunLeftItsStop|TestRelay_DropsAMailboxMessageThatKeepsFailing|TestRelay_MailsTheOrchNothingForAnAgentWaitingOnItsAnswer|TestRelay_RelaysAQuestionThroughTheOrch|TestRelay_TakesOverTheOldModulesRecordAndMailbox|TestWriteForward_QuotesTheOriginalUnderItsInstruction|TestRelay_HoldsAHaltOnlyTheOperatorSettles|TestRelay_RecordsTheAnswerersDecision)$'
go test ./internal/stopclass -run '^(TestDecide_ActionRows|TestLevelAndVerdict_HoldTheirRecordedStrings|TestOperatorReach_BoardAndSlackOnlyAtAReadOn|TestReadStampedLevel|TestSettle_GivesARepeatingStopToTheOrch|TestSettle_TableRows)$'
go test ./internal/tendercli -run '^(TestInstallNetworkGate_TellsThePairsSlugAndInstallsNothingOutsideAHub|TestPauseAndResume_ApplyTheCallerRules|TestPauseResumeAndRevive_WriteLiftRefuseAndTellOverTheHub)$'
go test ./internal/triageagent -run '^(TestStart)$'
go test ./internal/viewcli -run '^(TestListHubs)$'
```

## Merge danger

**Door:** one-way
**Blast radius:** autonomy

The reconcile rewrites stored config to the new names, and a revert does not restore it.
A binary without this change refuses `off` and `on`,
so hubs shared between machines need the new build on each of them.
