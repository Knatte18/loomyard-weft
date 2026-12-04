# Card 1 — autonomy-level-names

**Create:**
- `plan:internal/stopclass#LevelHalts` -> `const LevelHalts Level = "halts"`
- `plan:internal/stopclass#Levels` -> `func Levels() []Level`
- `plan:internal/stopclass#ReadStampedLevel` -> `func ReadStampedLevel(stamp string) (Level, bool)`
- `plan:internal/stopclass_test#TestReadStampedLevel` -> `func TestReadStampedLevel(t *testing.T)`
- `plan:internal/beamsetting#AutonomyHalts` -> `const AutonomyHalts = string(stopclass.LevelHalts)`
- `plan:internal/dobbyengine#AutonomyHalts` -> `const AutonomyHalts AutonomyLevel = stopclass.LevelHalts`
- `plan:internal/dobbyengine#renamedAutonomyBooleans` -> `func renamedAutonomyBooleans() map[string]map[string]string`
- `plan:internal/orchengine#autonomyLines` -> `var autonomyLines map[stopclass.Level]string`

**Delete:**
- `internal/stopclass#LevelOn`
- `internal/beamsetting#AutonomyOn`
- `internal/dobbyengine#AutonomyOn`
- `internal/orchengine#AutonomyLevel`
- `internal/orchengine#AutonomyOff`
- `internal/orchengine#AutonomyOn`
- `internal/orchengine#AutonomyFull`
- `internal/orchengine#autonomyOnLine`
- `internal/orchengine#autonomyFullLine`
- `internal/orchengine#autonomyOffLine`
- `internal/orchcli#orchAutonomy`
- `internal/orchcli#TestOrchAutonomy_KeepsEachLevel`
- `internal/hubgeom#autonomyTexts`

**Edit:**
- `internal/stopclass#LevelOff`
- `internal/stopclass#LevelFull`
- `internal/stopclass#Level`
- `internal/stopclass#Settle`
- `internal/stopclass/doc.go`
- `internal/stopclass_test#retriedOnce`
- `internal/stopclass_test#handedOn`
- `internal/stopclass_test#waited`
- `internal/stopclass_test#orchOnly`
- `internal/stopclass_test#alwaysSevere`
- `internal/stopclass_test#TestLevelAndVerdict_HoldTheirRecordedStrings`
- `internal/stopclass_test#TestSettle_ReadsOperatorThenLymThenOrch`
- `internal/beamsetting#AutonomyOff`
- `internal/beamsetting#AutonomyFull`
- `internal/beamsetting#AutonomyValues`
- `internal/dobbyengine#AutonomyLevel`
- `internal/dobbyengine#AutonomyOff`
- `internal/dobbyengine#AutonomyFull`
- `internal/dobbyengine#AutonomyLevel.On`
- `internal/dobbyengine#checkTaskSetting`
- `internal/dobbyengine#LoadConfig`
- `internal/dobbyengine#LookupAutonomy`
- `internal/dobbyengine#LookupWithSource`
- `internal/dobbyengine#ReadState`
- `internal/dobbyengine/template.yaml`
- `internal/dobbyengine/doc.go`
- `internal/dobbyengine#TestAutonomyLevels_EveryCheckingPathTakesTheThreeLevels`
- `internal/dobbyengine#TestLookupTaskSettings`
- `internal/dobbyengine#TestLookupTaskSettings_BoardEntryPlaces`
- `internal/dobbyengine#TestMoveHubDefaultsToPrime`
- `internal/dobbyengine#TestHubDefaultSettings_RefusesAFileThatDoesNotParse`
- `internal/dobbyengine#TestIntakeStep_UnderFull`
- `internal/dobbyengine#TestIntakeStep_HoldsWhatFullCannotVouchFor`
- `internal/dobbyengine#TestIntakeStep_BelowFullConcludesOnly`
- `internal/dobbyengine#newSevereHarness`
- `internal/dobbyengine#TestSevereHalts_OperatorVerdictIsPosted`
- `internal/dobbyengine#TestSevereHalts_SlackReachWarning`
- `internal/orchengine#Paths`
- `internal/orchengine#WithLaunchFacts`
- `internal/orchengine#orchengineAllowedImports`
- `internal/orchengine/doc.go`
- `internal/orchengine#TestWithLaunchFacts`
- `internal/orchengine#TestResumeContext_RendersPointerPerPhaseAndWritesMark`
- `internal/orchengine#TestWatcher_AutoCompactionReloadsPluginsThenPointer`
- `internal/orchengine#TestWatcher_HandoffCompleteClearsThenResumes`
- `internal/orchengine#TestWatcher_HookDeliveredPointerIsSkippedAndAnythingElseIsTyped`
- `internal/orchengine#TestCompact_HookDeliveredPointerIsSkippedAndAStaleMarkIsTyped`
- `internal/orchcli#orchPaths`
- `internal/orchcli#StampAutonomy`
- `internal/orchcli/doc.go`
- `internal/orchcli#TestStart_ResumesTheRecordedSession`
- `internal/orchcli#TestNotifyHalt_CarriesTheRunsAutonomy`
- `internal/orchcli#writeBeamAutonomy`
- `internal/beamcli#nextAutonomy`
- `internal/beamcli#autonomyToggleWord`
- `internal/beamcli#autonomyBarCmd`
- `internal/beamcli#autonomyStepCmd`
- `internal/beamcli/doc.go`
- `internal/beamcli#TestAutonomyToggle_StepsOffOnFullAndPrintsEachLevel`
- `internal/beamcli#TestStepAutonomy_WritesTheLevelOfTheBeamItRunsIn`
- `internal/beamcli#refusalPrefix`
- `internal/beamcli#TestHubDobbyDeps_RunNoticePostCarriesTheRunsAutonomy`
- `internal/beamcli#TestHubDobbyDeps_RunListingPostsARefusedAutonomy`
- `internal/beamcli#TestHubDobbyDeps_RunSettingsReadTheBoardOncePerTick`
- `internal/beamcli#TestHubIntakeDeps_ReadsTheBoard`
- `internal/reedengine#AutonomyToggleOn`
- `internal/reedengine#autonomyOnCondition`
- `internal/reedengine#autonomyButtonFormat`
- `internal/reedengine/doc.go`
- `internal/reedengine#TestStatusFormatActions_TogglesFollowTheFollowButton`
- `internal/hubgeom#readBeamSettings`
- `internal/hubgeom#Autonomy`
- `internal/hubgeom/doc.go`
- `internal/hubgeom_test#TestAutonomy`
- `internal/hubgeom_test#TestTaskSettingChain`
- `internal/hubgeom_test#TestBeamModes`
- `internal/hubgeom_test#TestBeamModes_AFailedReadCostsItsOwnValue`
- `internal/arbiterstop#RuleBudget`
- `internal/arbiterstop/doc.go`
- `internal/arbiterstop#TestRuleBudget`
- `internal/arbiterstop#TestCheckStop_CarriesAutonomy`
- `internal/loomcli#circlingFake.deps`
- `internal/loomcli#TestArbiterVerb_FilesTheDeferredNote`
- `internal/loomcli#TestCirclingVerb_Records`
- `internal/loomcli#TestCirclingVerb_AcceptsFinalizeFixReviewHalt`
- `internal/loomcli#TestRunAutonomy_ForcesTheRunsKeysOverARealHub`
- `internal/shedarbiter#TestCall_SpawnPath`
- `internal/shedarbiter#TestCall_VerdictOutcomes`
- `internal/shedarbiter#TestSeam_JudgeDeferredNote`
- `internal/sheddriver#TestGoDriver_BoundedRowsSettleOnceThenHandBack`
- `internal/sheddriver#TestGoDriver_FailedBoardSyncHandsBackWithNoRestep`
- `internal/sheddriver#TestGoDriver_HaltCountCountsEarlierStops`
- `internal/sheddriver#TestGoDriver_HandBackClassOfAStop`
- `internal/sheddriver#TestGoDriver_RepeatedFailedHandBacks`
- `internal/sheddriver#TestGoDriver_RestartAtABlockedStop`
- `internal/sheddriver#TestGoDriver_ThirdAgentFailureAtARowIsSevere`
- `internal/battencli#TestNotifyRunParent_CarriesTheRunsAutonomy`
- `internal/configcli#TestDispatchLayers`
- `internal/configreg#TestPrepareRunSettings`
- `internal/configsync#TestReconcileHubWideAt_SeedsFromHubPrimeOrTemplate`
- `internal/landingshed#TestFinalize_ConfigChangeNotice`
- `internal/boardcli_test#stepProjectRunSettings`
- `internal/boardengine_test#TestNewTask_PlainProjectRunSettings`
- `internal/hubreconcile_test#boardBeamSettings`
- `internal/hubreconcile_test#TestEnsure_AFailedBoardWriteIsRestoredAndCommittedLater`
- `internal/hubreconcile_test#TestEnsure_FailedPairCommitKeepsAConfigFileWrittenBesideTheWalk`
- `internal/hubreconcile_test#TestEnsure_KeepsARefusedBeamValueInTheBoardAndStamps`
- `internal/hubreconcile_test#TestEnsure_MovesTheHubsBeamSettingsIntoThePrime`
- `contracts/stencils/loom/loom-template-arbiter.md`

**Intent:**
Rename beam.autonomy's levels to `off`, `halts` and `full` (D1), declared once in `internal/stopclass`, and refuse the old values with the new one as the way forward (D2's refusal half).
The migration of stored values is card 2's.

In `internal/stopclass`:
- `LevelOff` becomes `"off"`, `plan:internal/stopclass#LevelHalts` replaces `LevelOn` as `"halts"`, and `LevelFull` stays `"full"`; `Level`'s doc names the three.
- `plan:internal/stopclass#Levels` returns the three levels in toggle order: off, halts, full.
- `plan:internal/stopclass#ReadStampedLevel` is the one alias reader of a stamped level (D2):
  it answers each new name as itself, `false` as off, `true` as halts and `unattended` as full, and false for any other text.
  Its doc says it serves stamped records alone, never a config layer, `run_settings` or `lym config` set.
- `Settle`'s `switch` reads `LevelHalts` where it read `LevelOn`; its doc and the package doc name `off`, `halts` and `full`.
- The test grids key `LevelHalts`; `TestLevelAndVerdict_HoldTheirRecordedStrings` pins `"off"`, `"halts"`, `"full"`;
  `plan:internal/stopclass_test#TestReadStampedLevel` is one table test, tier0, with rows for each new name, `false`, `true`, `unattended`, and `on`, `""` and `maybe` read as no level.
  It adds well under 1 second to a tier0 run.

In `internal/beamsetting`, `AutonomyOff`, `plan:internal/beamsetting#AutonomyHalts` and `AutonomyFull` become `string(stopclass.LevelOff)` and so on, and `AutonomyValues` returns them in `stopclass.Levels` order.
`internal/stopclass` stays a leaf; `internal/beamsetting` gains the import.

In `internal/dobbyengine`:
- `AutonomyLevel` becomes the alias `type AutonomyLevel = stopclass.Level`, and its constants take `stopclass`'s values, `plan:internal/dobbyengine#AutonomyHalts` replacing `AutonomyOn`.
  `AutonomyLevel.On` answers halts or full until card 5 deletes it.
- `checkTaskSetting` takes for beam.autonomy only the text `off`, `halts` or `full`, tested with `slices.Contains(beamsetting.AutonomyValues(), text)`, never a `==` against a level constant, so card 9's scan passes it.
  A YAML boolean, or a text that `plan:internal/dobbyengine#renamedAutonomyBooleans` or `renamedAutonomyLevels` maps, is refused, marked `configengine.ErrInvalid`, naming the old value and its new name as the way forward,
  as `config key "beam.autonomy" in <where> is true, a level renamed halts; way forward: write halts in its place in <where>, with `<set command> --set autonomy=halts` for a worktree's file`.
  The way forward names the place `where` names, so it fits a worktree's file, a task's `run_settings` and a run profile's block alike.
  Any other value keeps today's refusal, naming `stopclass.Levels`.
  `plan:internal/dobbyengine#renamedAutonomyBooleans` maps beam.autonomy's `false` to `off` and `true` to `halts`; card 2 registers it as a rename.
  The doc of `LoadConfig`, `LookupAutonomy` and `LookupWithSource` names the three new levels.
- `ReadState` normalises the stamped `Triage.LastTick.Level` of a state record through `stopclass.ReadStampedLevel`, leaving an unknown stamp as it is, so a record written before the rename reads its level under the new name.
  It is the alias reader's production caller, as D2 asks for a dobby state record.
- `template.yaml`'s `autonomy:` line reads `autonomy: "off"` with a comment naming `off`, `halts` and `full` and what each lets the orch do, as D1 says, and the older-build caution names `off` and `halts` too.
  The `gate_hold_factor`, `gate_hold_min` and `halt_chase_min` comments read `halts or full` where they read `true or full`.
- `doc.go` names the levels `off`, `halts` and `full` where it names `false`, `true` or `full`.

In `internal/orchengine`, `Paths.Autonomy` (a field: its type changes to `func() stopclass.Level`, a nil seam reading off) replaces the int-typed level, which is deleted.
`WithLaunchFacts` picks its line from `plan:internal/orchengine#autonomyLines`, one line per `stopclass` level naming it: `Autonomy is off.`, `Autonomy is halts: ...` and `Autonomy is full: ...`, each pointing at role-autonomy.md as today; a level the map lacks reads the off line.
`orchengineAllowedImports` gains `internal/stopclass`, which `orchengine` now imports, so `TestSeamInvariants_AllowlistOnly` keeps passing.
`orchcli#orchPaths` passes `hubgeom.Autonomy` straight through, so `orchcli#orchAutonomy` and its test `TestOrchAutonomy_KeepsEachLevel` are deleted: the mapping they pinned is gone, and `TestWithLaunchFacts` pins each level's line.
`StampAutonomy`'s doc names `off`, `halts` or `full`.

The toggle (D1): `nextAutonomy` steps through `stopclass.Levels` by index, `off` to `halts` to `full` and back, a level outside them stepping to off.
`autonomyToggleWord` maps each level to `reedengine`'s word through a map keyed by level, never a `switch` on level constants; `reedengine#AutonomyToggleOn` becomes `AutonomyToggleHalts` with the bar word `autonomy-halts`, and `autonomyOnCondition` and `autonomyButtonFormat` draw `auto off`, `auto halts` and `auto full`.
`autonomyBarCmd`'s and `autonomyStepCmd`'s help name the new words and steps.
The board files' settings view: `hubgeom#readBeamSettings` shows the read level as its own text, so `autonomyTexts` is deleted and the view shows `halts`.
`hubgeom#Autonomy`'s doc and its failure logs say a failed read reads `off`.

`arbiterstop#RuleBudget` compares with `dobbyengine.AutonomyHalts`; card 4 makes it ask the table.
The arbiter stencil's comment names `off`, `halts` or `full`.

Every listed test that writes `true` or `false` as a level, in a layer, a `run_settings` or a stamp, or names `AutonomyOn`, `LevelOn` or the orch's int level, writes the new names instead,
so `halts` stands for `true` and `off` for `false`.
A test that pins a refused autonomy value as the text `"true"` (`TestEnsure_KeepsARefusedBeamValueInTheBoardAndStamps`, `TestHubDefaultSettings_RefusesAFileThatDoesNotParse`, `TestMoveHubDefaultsToPrime`) pins `"maybe"` instead, which card 2's rewrite of `true` leaves refused.
`TestAutonomyLevels_EveryCheckingPathTakesTheThreeLevels` drops its On column and holds rows for `off`, `halts` and `full` read, and for the boolean `true`, the boolean `false`, the text `"true"` and `unattended` refused with the way forward naming `halts`, `off`, `halts` and `full`:
the D2 criterion that a layer or `run_settings` holding `true` is refused naming `halts` (tier0, under 1 second added).
`TestAutonomyToggle_StepsOffOnFullAndPrintsEachLevel` and `TestStepAutonomy_WritesTheLevelOfTheBeamItRunsIn` pin the steps `off`, `halts`, `full`, and `TestBeamModes` the view's `halts`: the D1 criterion.

The repository search `grep -rn -E 'AutonomyOn|LevelOn|orchengine\.Autonomy|autonomy(: |=|": ?)(true|false)|autonomy-on' --include=*.go internal cmd` found every listed member.

**ImpactSummary:** A rename across the level's three declarations and every reader that names or stamps a level; config refuses the old values from here until card 2 migrates stored ones, and no Go branch changes what it decides.

**Commit:** 1: Name beam.autonomy's levels off, halts and full
