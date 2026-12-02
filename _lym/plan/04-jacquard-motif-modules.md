# Card 4 — jacquard-motif-modules

**Create:**
- `internal/loomengine/motif.yaml`
- `plan:internal/loomengine#JacquardModule` -> `const JacquardModule = "jacquard"`
- `plan:internal/loomengine#MotifModule` -> `const MotifModule = "motif"`
- `plan:internal/loomengine#retiredTapestryModule` -> `const retiredTapestryModule = "tapestry"`
- `plan:internal/loomengine#MotifConfig` -> `type MotifConfig struct`
- `plan:internal/loomengine#motifTemplate` -> `var motifTemplate string`
- `plan:internal/loomengine#MotifConfigTemplate` -> `func MotifConfigTemplate() string`
- `plan:internal/loomengine#MotifConfigOpenMaps` -> `func MotifConfigOpenMaps() []string`
- `plan:internal/loomengine#MotifConfigSpec` -> `func MotifConfigSpec() configengine.Spec`
- `plan:internal/loomengine#ValidateMotifLocalValues` -> `func ValidateMotifLocalValues(document []byte) error`
- `plan:internal/loomengine#LoadMotifConfig` -> `func LoadMotifConfig(dirs configengine.Dirs, module string) (MotifConfig, error)`
- `plan:internal/loomengine#motifMovedKeys` -> `func motifMovedKeys() map[string]string`
- `plan:internal/loomengine#motifCrossMoves` -> `func motifCrossMoves() []configengine.CrossMove`
- `plan:internal/loomengine#loomMovedAway` -> `func loomMovedAway() map[string]string`
- `plan:internal/loomengine#TestLoadMotifConfig` -> `func TestLoadMotifConfig(t *testing.T)`
- `plan:internal/loomengine#TestLoadConfig_WarnsOfADiscussionBlockInLoom` -> `func TestLoadConfig_WarnsOfADiscussionBlockInLoom(t *testing.T)`
- `plan:internal/configreg#crossMoveTable` -> `func crossMoveTable(document []byte, prefix []string) (map[string]string, error)`
- `plan:internal/loomcli#discussionAskParentModule` -> `const discussionAskParentModule = loomengine.MotifModule`

**Delete:**
- `internal/loomengine#tapestryModule`

**Edit:**
- `internal/loomengine/template.yaml`
- `internal/loomengine/jacquard.yaml`
- `internal/loomengine#Config`
- `internal/loomengine#ConfigOpenMaps`
- `internal/loomengine#ConfigSpec`
- `internal/loomengine#loomMovedKeys`
- `internal/loomengine#LoadConfig`
- `internal/loomengine#ValidateLocalValues`
- `internal/loomengine#tapestryPlanKeyWayForward`
- `internal/loomengine#AutonomyForcedSetting` -> `func AutonomyForcedSetting(module, key string) (value bool, forced bool)`
- `internal/loomengine#reviewPerches`
- `internal/loomengine#FullKeyName`
- `internal/loomengine#loomSegmentModelSource`
- `internal/loomengine#resolveAssistModels`
- `internal/loomengine#DiscussionTable`
- `internal/loomengine#discussionLensDirective`
- `internal/loomengine#planLensDirective`
- `internal/loomengine#PlanTable`
- `internal/loomengine#PartsTable`
- `internal/loomengine#PartsPlanTable`
- `internal/loomengine#tapestryTemplate`
- `internal/loomengine#TapestryConfig`
- `internal/loomengine#TapestryConfigOpenMaps`
- `internal/loomengine#TapestryConfigSpec`
- `internal/loomengine#ValidateTapestryLocalValues`
- `internal/loomengine#LoadTapestryConfig`
- `internal/loomengine#tapestryMovedKeys`
- `internal/loomengine#PlanConfig`
- `internal/loomengine#PartsConfig`
- `internal/loomengine#PlanAheadConfig`
- `internal/loomengine#Config.PlanTimeout`
- `internal/loomengine#Config.PartsChairTimeout`
- `internal/loomengine#CapParentJudgeWait`
- `internal/loomengine#CapParentReviewWait`
- `internal/loomengine#advisorShapeError`
- `internal/loomengine#advisorWayForward`
- `internal/loomengine#DiscussionAdvisorList`
- `internal/loomengine#partsDepthFragments`
- `internal/loomengine#PlanAheadCheckModelKey`
- `internal/loomengine#seedLoomConfig`
- `internal/loomengine#seedTapestryConfig`
- `internal/loomengine#seedLoomAndTapestry`
- `internal/loomengine#TestLoadConfig_Loads`
- `internal/loomengine#TestLoadConfig_Refuses`
- `internal/loomengine#TestLoadTapestryConfig`
- `internal/loomengine#TestApplyAutonomy`
- `internal/loomengine#TestConfigTemplate_ContainsEveryConfigYAMLTag`
- `internal/loomengine#TestConfigTemplate_ImplementerDefaultsToWebsterAndAcceptsALocalValue`
- `internal/loomengine#TestSetDiscussionAdvisors_LoadsBack`
- `internal/loomengine#discussionTableConfig`
- `internal/loomengine#TestDiscussionTable`
- `internal/loomengine#TestDiscussionTable_Refuses`
- `internal/loomengine#planTableConfig`
- `internal/loomengine#TestPlanTable`
- `internal/loomengine#partsTableConfig`
- `internal/loomengine#TestPartsTable`
- `internal/loomengine#partsPlanConfig`
- `internal/loomengine#TestPartsPlanTable`
- `internal/loomengine#TestResolveReview`
- `internal/loomengine#TestResolveReview_Assist`
- `internal/loomengine#TestResolveJudge`
- `internal/loomengine#TestResolveReviewAndJudge_MalformedSpec`
- `internal/loomengine#TestCapParentReviewWait`
- `internal/configreg#Modules`
- `internal/configreg#MoveSettings`
- `internal/configreg#MoveRunSettings`
- `internal/configreg#TestMoveSettings`
- `internal/configreg#TestModules_EveryTemplateKeyClassified`
- `internal/configreg#TestModules_LocalLayerRefusals`
- `internal/configreg#TestLookup`
- `internal/configreg#TestNames`
- `internal/configreg#TestPrepareRunSettings`
- `internal/configreg#TestLayerRunSettings`
- `internal/configreg#TestProfilesCheckLoad`
- `internal/configreg#TestSettingLookup`
- `internal/configreg#writeTapestryDefault`
- `internal/configsync#TestReconcileAll`
- `internal/configsync#TestReconcileAll_SparseLayers`
- `internal/configsync#TestReconcileHubWideAt_SeedsFromHubPrimeOrTemplate`
- `internal/configsync#TestReconcileHubWideAt_SeedOnlyFileFollowsItsTemplate`
- `internal/shedcli#TestArmFromSeed_RefusalPrecedence`
- `internal/shedcli#parityLightweightWiringStatusSucceedsWhenRunRefuses`
- `internal/testkit/envkit#TestFullEnv_FillsEverySeam`
- `internal/beamcli#TestHubLandDeps_FileTaskReleasesTheTaskAndCodeReviewCapsReadTheHubConfig`
- `internal/beamcli#TestWireDobby_StaleStampReconcilesTheHubBase`
- `internal/loomcli#TestWithRiskBudget_FollowsTheTaskChange`
- `internal/loomcli#TestRiskBudget_ReachesEveryReaderOfTheCodeReviewBudget`
- `internal/webstercli#seedLoomConfigWithFriction`
- `internal/webstercli#TestWireHub_FrictionDirResolution`
- `internal/configcli#TestConfigOverRealHub`
- `internal/configcli#TestConfigReconcileInGitRepo`
- `internal/configcli#TestDispatchLayers`
- `internal/configcli#TestDispatchSet`
- `internal/configcli#TestDispatchSetProfiles`
- `internal/configcli#TestEditOne`
- `internal/configcli#TestPrint`
- `internal/configcli#TestPrintResolved`
- `internal/runprofile/template.yaml`
- `internal/runprofile/doc.go`
- `internal/runprofile#jacquardSettings`
- `internal/runprofile#ReinterpretJacquardBlocks`
- `internal/runprofile_test#TestReinterpretJacquardBlocks`
- `internal/runprofile_test#TestLoad`
- `internal/runprofile_test#TestSettings`
- `internal/runprofile_test#TestTemplateLadder`
- `internal/runprofile_test#TestTemplateDocsProfile`
- `internal/runprofile_test#TestFormerRecipeNameRefusal`
- `internal/reviewbudget#TestCheckResolved`
- `internal/loomcli/doc.go`
- `internal/loomcli#implementerSetting`
- `internal/loomcli#autonomySettingLookup`
- `internal/loomcli#loomCLI.withTapestry`
- `internal/loomcli#perchHardCap`
- `internal/loomcli#loomCLI.loomReviewBudget`
- `internal/loomcli#loomCLI.reviewBudget`
- `internal/loomcli#loomCLI.validatePartsCmd`
- `internal/loomcli#loomCLI.wire`
- `internal/loomcli#planReviewSegment`
- `internal/loomcli#segmentConfigFile`
- `internal/loomcli#askParentModule`
- `internal/loomcli#askParentSetting` -> `func askParentSetting(setting func(module, key string) (any, error), module, key string) bool`
- `internal/loomcli#baseParentSeat` -> `func baseParentSeat(in parentSeatInputs, perch loomengine.Perch, module, key string) *shedadapters.ParentReviewSeat`
- `internal/loomcli#discussionParentSeat`
- `internal/loomcli#codeParentSeat`
- `internal/loomcli#fastDeadlineLoomConfig`
- `internal/loomcli#hubLocation`
- `internal/loomcli#partsFixture`
- `internal/loomcli#seedLoomConfigWithInteractive`
- `internal/loomcli#seedLoomConfigWithKeys`
- `internal/loomcli#seedTapestryConfig`
- `internal/loomcli#TestAskParentSetting_ReadsTheBooleanSetting`
- `internal/loomcli#TestAutonomySettingLookup`
- `internal/loomcli#TestParentSeats_BuildEachSeatFromItsOwnPerch`
- `internal/loomcli#TestPerchHardCap`
- `internal/loomcli#TestRenumberDepsFor`
- `internal/loomcli#TestRunAutonomy_ForcesTheRunsKeysOverARealHub`
- `internal/loomcli#TestWire_DarnRecipe`
- `internal/loomcli#TestWire_DefaultConfig`
- `internal/loomcli#TestWire_DiscussionTableEvaluatesToExpectedShape`
- `internal/loomcli#TestWire_LanguageSkills`
- `internal/loomcli#TestWire_ReviewKeysReachTheEnv`
- `internal/loomcli#TestWriterFixerOn`
- `internal/loomcli#TestSpecFor_FillsRunIdentityForSelf`
- `internal/loomcli#seedLoomConfigWithFriction`
- `internal/shuttleparity#loomConfigOf`
- `internal/shuttleparity#newParityFixture`
- `internal/fabriccli#websterInFlightWarnings`
- `internal/fabriccli_test#TestCommand_MergeScenario`
- `internal/battencli#fixerTimeout`
- `internal/battencli#pairImplementer`
- `internal/battencli#TestPrepareRunSettings`
- `internal/battencli#TestReadAgentActivity_ReadsLiveRunsAndTheWaitMarker`
- `internal/shedrecipe#resolveGateSpec`
- `internal/shedrecipe#resolvePlainGateClosure`
- `internal/shedrecipe#planLensesSet`
- `internal/shedrecipe#planWriteEntry`
- `internal/shedrecipe#planWriteGateSpec`
- `internal/shedrecipe#implementerEntry`
- `internal/shedrecipe#settingRef`
- `internal/shedrecipe#SegmentSettings`
- `internal/shedrecipe#aheadCheckTestConfig`
- `internal/shedrecipe#aheadCheckTestSettings`
- `internal/shedrecipe#implementerTestConfig`
- `internal/shedrecipe#newImplementerTestEnv`
- `internal/shedrecipe#partsMaxSetting`
- `internal/shedrecipe#TestAheadCheckSettings`
- `internal/shedrecipe#TestBouncerEntry_ConstructionFailures`
- `internal/shedrecipe#TestBurlerFixEntry_GateConfig`
- `internal/shedrecipe#TestBurlerReviewEntry_ClusterFan`
- `internal/shedrecipe#TestDependencyAwaitEntry_RealignCap`
- `internal/shedrecipe#TestDiscussionWriteEntry_GateConfig`
- `internal/shedrecipe#TestImplementerEntry_ForwardsTheRestOfTheRowConfig`
- `internal/shedrecipe#TestImplementerEntry_RefusesAnUnusableSetting`
- `internal/shedrecipe#TestPlanWriteEntry_GateConfig`
- `internal/shedrecipe#TestResolveGateSpec_Rejections`
- `internal/shedbuild#engineMinimalConfig`
- `internal/shedbuild#TestBuild_EntryGate`
- `internal/shedbuild#TestBuild_Errors`
- `internal/loomshed/doc.go`
- `internal/loomshed#implementerGuard`
- `internal/loomshed#newAwaitFixture`
- `internal/loomshed#TestDependencyAwait_Call_Stucks`
- `internal/loomshed#TestImplementerGuard`
- `internal/weaverengine/doc.go`
- `internal/weaverengine#Implementer`
- `internal/weaverengine#ActiveDeps`
- `internal/weaverengine#settingRefusal`
- `internal/weaverengine#settingImplementer`
- `internal/weaverengine_test#TestActive`
- `internal/boardcli#Command`
- `internal/boardcli#storeVerbs`
- `internal/testkit/envkit#FullEnv`
- `internal/loomrecipe#checkSegmentBudgets`
- `internal/loomrecipe#planSplitSetting`
- `internal/loomrecipe#TestGateFixerSetting`
- `internal/loomrecipe#TestNoGatedRowAuthorizesForkSubagents`
- `internal/loomrecipe#TestPlanSplitRows`
- `internal/loomrecipe#TestReviewBudget_NegativeRefused`
- `internal/loomrecipe#TestShippedRecipes_FanSettingsAgreeWithinSegment`
- `internal/loomrecipe#TestTapestryBlocks`
- `internal/loomrecipe#wantSequenceOrder`
- `contracts/stencils#LoomFragmentPartsLight`
- `contracts/stencils#LoomFragmentPartsMedium`
- `contracts/recipes/jacquard-recipe.yaml`
- `contracts/recipes/motif-recipe.yaml`

**Uses:**
- `plan:internal/configengine#CrossMove`
- `internal/configengine#Spec`
- `internal/configengine#KeyName`
- `plan:internal/yamlengine#AreaLeafMoves`
- `internal/yamlengine#MoveKeys`
- `internal/loomengine#validateDiscussionAdvisors`
- `internal/loomengine#reviewPerchNames`
- `internal/loomengine#loadResolved`
- `internal/testkit/logcapture#Capture`
- `internal/battencli#TestWire_EverySeamFilled`
- `internal/loomcli#TestWire_BeamRecipe`
- `internal/loomcli#TestWire_EverySeamFilled`
- `internal/loomcli#TestWire_SamplerRecipe`
- `internal/testkit/envkit#TestNilSeams_ReportsExactPaths`
- `internal/testkit/envkit#TestNilSeams_SkipsNilLegalPaths`
- `internal/shuttleparity/doc.go`
- `internal/fabriccli/doc.go`
- `internal/shedrecipe/doc.go`
- `internal/boardcli/doc.go`
- `internal/loomrecipe/doc.go`

**Intent:**
Replace the `tapestry` module by `jacquard` and `loom`'s `discussion:` block by the `motif` module (D1), switch every reader, recipe, test and doc to the new names (D6), and carry settings blocks across modules (D4's in-memory and block move), in one card so the tree builds and its tier0 tests pass after it.
The card covers every instance of a `tapestry` or `loom.discussion` config key across the repository, but the stencil, spec, orch-role, overview and glossary prose, which Card 5 renames since no gate reads it.
The repository search that found them is `grep -rnE 'tapestry\.[a-z_]|tapestry\.yaml|loom\.discussion|lym config tapestry|"tapestry", "|Module: "tapestry"|discussion:|discussion_[a-z]' internal contracts docs/overview.md`, then the same search without `--include` over `.md` and `.yaml` files; a hit naming the recipe `tapestry`, a profile's recipe block, a `_lym/discussion/` path or a test's arbitrary key fixture (as in `seatengine`, `burlerengine`, `shuttleengine` and `yamlengine` tests, which pass any module name through) stays.
Dated research records under `docs/research/`, `internal/configsync/testdata/profiles-flat.yaml` (the pre-move profiles file the block move is tested on) and `internal/loomrecipe/testdata/tapestry-rows-before-motif.yaml` (the pre-split rows) record old states and stay as written.

**loomengine.**
`JacquardModule` and `MotifModule` are the named module constants every reader uses (PATTERN-config-key-names); `tapestryModule` goes, its users switching to `JacquardModule`, and `retiredTapestryModule` names the retired module only for the cross-module table.
`TapestryConfigSpec` takes `Name: JacquardModule` and `CrossMoves: []configengine.CrossMove{{Module: retiredTapestryModule}}`, every key of `tapestry` moving to the same path (D2); its template, open maps, categories and in-module `tapestryMovedKeys` stay as they are, with comments naming `jacquard.*` keys and `jacquard.yaml`.
`jacquard.yaml`'s comments name `jacquard.plan.*`, `jacquard.parts.*` and `jacquard.plan_ahead.*`.
`motif.yaml` holds `template.yaml`'s `discussion:` block byte for byte with its comments renamed to `motif.discussion.*`, and `template.yaml` drops the block; a comment there that names `tapestry.plan.*` names `jacquard.plan.*`.
`motif.go` holds `motifTemplate` (embedding `motif.yaml`), `MotifConfig` (one field, `Discussion DiscussionConfig` with tag `discussion`), `MotifConfigTemplate`, `MotifConfigOpenMaps` (the `discussion.*` entries `ConfigOpenMaps` drops), `MotifConfigSpec`, `ValidateMotifLocalValues`, `LoadMotifConfig`, `motifMovedKeys` and `motifCrossMoves`.
`MotifConfigSpec` carries the discussion categories `ConfigSpec` drops, the discussion perch's budget categories, `MovedKeys: motifMovedKeys()` and `CrossMoves: motifCrossMoves()`.
`motifMovedKeys` holds the flat `discussion_*` entries `loomMovedKeys` drops, each mapped to its nested path, so `discussion_max_bounces` nests to `discussion.max_bounces`; `loomMovedKeys` keeps every other entry and drops the bare `discussion` entry too (D1).
`motifCrossMoves` returns `{Module: loomModule, Key: areaDiscussion, Path: areaDiscussion, ScalarLeaf: leafModel}`, so a scalar `loom.discussion` lands at `motif.discussion.model`, and one entry per key of `motifMovedKeys`, `{Module: loomModule, Key: k, Path: k}`, so a flat name keeps its flat name through the cross pass and `motif`'s own table nests it (D2).
`ConfigSpec` drops the discussion categories and the discussion perch's budget categories and sets `MovedAway: loomMovedAway()`: `discussion` to `motif.discussion`, and each flat `discussion_*` name to the full nested `motif` name, rendered through `configengine.KeyName`; with Card 2 that refuses `lym config loom --set discussion.<key>=…` naming `motif.discussion.<key>` and refuses a `loom.local.yaml` holding a `discussion:` block (D5).
`reviewPerches` drops `PerchDiscussion`, so `ValidateLocalValues` checks the loom perches only and `ValidateMotifLocalValues` runs `reviewbudget.CheckLocal(MotifModule, …)` over the discussion perch.
`Config.Discussion` takes the tag `yaml:"-"`, like `Plan` and `Parts`.
`LoadMotifConfig` loads `motif` strictly through `loadResolved` and runs the discussion checks `LoadConfig` runs today (model, advisors through `validateDiscussionAdvisors`, lists, fans, judge and seed, gate fixer, timeouts, budgets), each refusal naming `motif.discussion.<key>`.
`LoadConfig` stops checking the discussion area and sets `cfg.Discussion` from `LoadMotifConfig(dirs, MotifModule)` over the same dirs, as `LoadTapestryConfig` already reads `loom`'s review keys; every reader of `Config.Discussion` (the Discussion table, the review resolution, `Caps`, `ApplyAutonomy`, the loomcli wiring and shuttleparity) then reads the `motif` values with no change of its own.
A `discussion:` block an older build writes into a worktree or hub `loom.yaml` is a key the `loom` template lacks: the load warns through `warnUnknownKeys` with that layer's reconcile command and ignores it (D5).
`AutonomyForcedSetting` takes the module: it forces `loom.raddle.auto_approve` and `motif.discussion.interactive` and nothing else; its caller `autonomySettingLookup` passes the module for both `loom` and `motif`.
`FullKeyName` answers `motif` for a path under `discussion` and `jacquard` for one under `plan`, `parts` or `plan_ahead`.
`loomSegmentModelSource`, `resolveAssistModels`, `PartsTable`, `PartsPlanTable` and `planLensDirective` name `JacquardModule`; `DiscussionTable` and `discussionLensDirective` name `MotifModule` in their model keys and lens keys.
`tapestryPlanKeyWayForward`, the refusal of a plan key in `loom.yaml`, names module `jacquard` (D6).
The other listed loomengine members change only comments and messages that name a `tapestry.<key>` or `loom.discussion.<key>`; the file comments of `config.go`, `keys.go`, `movedkeys.go`, `jacquard.go` and `plan.go` (which names `tapestry.plan.lenses` twice, edited through `PlanTable`) follow.

**configreg.**
`Modules` registers `jacquard` (the old `tapestry` entry renamed, `CheckLoad: checkLoadNamed(loomengine.LoadTapestryConfig, loomengine.JacquardModule)`) and `motif` (`Template: loomengine.MotifConfigTemplate`, `OpenMaps: loomengine.MotifConfigOpenMaps()`, `CheckValues: loomengine.ValidateMotifLocalValues`, `CheckLoad: checkLoadNamed(loomengine.LoadMotifConfig, loomengine.MotifModule)`, `Spec: loomengine.MotifConfigSpec`), both per-worktree, and no `tapestry`.
`crossMoveTable` builds one block's cross-module leaf table: for each registered module's `CrossMoves` entry, `yamlengine.AreaLeafMoves` over `prefix`, with the old area `<entry.Module>[.<entry.Key>]`, the new area `<module>[.<entry.Path>]` and the entry's `ScalarLeaf`, merged into one map.
`MoveSettings` runs `yamlengine.MoveKeys(document, prefix, crossMoveTable(document, prefix))` before its loop over each module's `MovedKeys`, so a flat `loom.discussion_max_bounces` reaches `motif.discussion_max_bounces` first and `motif`'s own table then nests it (D4); its lines read `moved tapestry.plan.max_bounces to jacquard.plan.max_bounces`, as the in-module lines read, and an emptied old module key leaves no `{}` behind, since `MoveKeys` removes an emptied parent.
`MoveRunSettings` follows, as it calls `MoveSettings` on a settings map; `hubreconcile`'s carry of `run_settings` and `configsync`'s block move of `profiles.yaml` and `profiles.template-base` then move both modules with no change of their own.

**runprofile.**
`template.yaml` names `motif: {discussion: …}` where its blocks hold `loom: {discussion: …}` and `jacquard: {plan: …}` where they hold `tapestry: {plan: …}`, with its header comments; the recipe block names stay (Scope).
`jacquardSettings` leaves module `motif` out of the derived `jacquard` recipe block, beside the `loom.discussion` it leaves out today, so the derived block holds no Discussion setting whichever of the reinterpretation and the block move runs first (D4); it names the module through `loomengine.MotifModule`, which runprofile imports with no cycle, since loomengine depends on neither runprofile nor configreg.
`ReinterpretJacquardBlocks`'s doc comment and the rewrote line it builds name both `loom.discussion` and module `motif` as what the derived `jacquard` block leaves out;
`TestReinterpretJacquardBlocks` matches each rewrote line by its opening only, so the new wording changes none of its rows, and its doc comment names module `motif` beside `loom.discussion` too.
`doc.go` lines 34-45 say so and name the `jacquard` module for the plan perch keys.

**Readers.**
Each Go reader names the module through `loomengine.JacquardModule` or `loomengine.MotifModule`: `implementerSetting`, `websterInFlightWarnings` and `pairImplementer` read `jacquard.implementer`; `resolvePlainGateClosure` reads `jacquard.parts.max` and `planLensesSet` reads `jacquard.plan.lenses`; `withTapestry`, `perchHardCap`, `loomReviewBudget`, `validatePartsCmd` and `loomConfigOf` load `LoadTapestryConfig(dirs, loomengine.JacquardModule)`; `segmentConfigFile` answers `jacquard.yaml` for the plan perch and `motif.yaml` for the discussion perch.
The Discussion-Review parent seat reads `motif.discussion.review_ask_parent`: `discussionParentSeat` passes `discussionAskParentModule` and `codeParentSeat` passes `askParentModule` through the re-signed `baseParentSeat` to the re-signed `askParentSetting`, whose warning names the key in its own module.
`perchHardCap` picks the raise's owner by the cap's key, as it does today for the plan perch: `MotifConfigSpec` when `caps.HardKey` is `reviewbudget.HardKey("discussion")`, and the loom spec otherwise, so the shipped 0 discussion cap, which falls back to `review.hard_max_bounces`, names `lym config loom`.
`loomReviewBudget`'s template fallback unmarshals `MotifConfigTemplate()` into a `MotifConfig` and sets `Config.Discussion` from it, beside the loom and jacquard templates it reads today, so its Discussion soft cap stays the template's `discussion.max_bounces`.
Messages and comments that name `lym config tapestry` or a `tapestry.<key>` name `lym config jacquard` and `jacquard.<key>`: `settingRefusal`, `settingImplementer`, `implementerGuard`, `implementerEntry`'s example, `checkSegmentBudgets`, the `boardcli` help example (`{"jacquard":{…}}` inside the `tapestry` recipe block), `FullEnv`'s realign-cap key and the `stencils.go` comments.
`jacquard-recipe.yaml` names `jacquard.*` and `motif-recipe.yaml` names `motif.discussion.*` in every setting reference and comment (D6); the recipes stay in this card because `CheckSettingKey` reads them.

**Tests.**
Every listed test, helper and fixture that names a `tapestry` module key, a `loom.discussion` key or `lym config tapestry` names the `jacquard` or `motif` one, and one that seeds `tapestry.yaml` or a loom `discussion:` block seeds `jacquard.yaml` or `motif.yaml`; a config-package row that used `loom`'s `discussion.timeout_min` only as a sample loom key takes a key of another `loom` area, as `code.max_bounces`, so each row keeps what it asserts.
`LoadConfig` now needs a `motif.yaml` base wherever it finds a `loom.yaml` base, so every listed helper that writes a `loom.yaml` base (`seedLoomConfig`, `seedLoomConfigWithKeys`, `hubLocation`, `newParityFixture` and the rest) writes the shipped `motif.yaml` beside it, and so does each hand-written fixture in the listed test members (`TestHubLandDeps_FileTaskReleasesTheTaskAndCodeReviewCapsReadTheHubConfig`, `TestWireDobby_StaleStampReconcilesTheHubBase`, the two `loomcli` risk-budget tests and `TestWireHub_FrictionDirResolution`); `config_test.go`'s file comment says its tests seed both files.
Both `seedLoomConfigWithFriction` helpers, `webstercli`'s and `loomcli`'s (`internal/loomcli/wiring_test.go`), move the `discussion:` block out of their `loom.yaml` literal into a `motif.yaml` they write beside it.
`TestSpecFor_FillsRunIdentityForSelf` derives each review row's expected cap from `ConfigTemplate()` unmarshalled into `loomengine.Config`; with `Config.Discussion` tagged `yaml:"-"` it takes the Discussion perch's expected soft cap from `MotifConfigTemplate()`'s `discussion.max_bounces`, the value `loomReviewBudget`'s fallback now reads, and the row is checked to fail with that fallback removed.
A hub gets its `motif.yaml` from the walk's seed of every registered module.
`TestArmFromSeed_RefusalPrecedence` and `parityLightweightWiringStatusSucceedsWhenRunRefuses` break their `loom.yaml` with `driver: "::not-a-valid-modelspec::"`, a model key the `loom` template keeps, since a `discussion` key there now only warns.
`TestFullEnv_FillsEverySeam` asks `TemplateSetting("jacquard", "plan.auto_accept")`.
`TestReconcileHubWideAt_SeedOnlyFileFollowsItsTemplate`'s expectations follow the rewritten profiles template, whose blocks name `jacquard` and `motif`.
`TestPerchHardCap` gains a discussion-perch row with the shipped 0 discussion cap, asserting the raise names `lym config loom` and `review.hard_max_bounces`.
`TestConfigOverRealHub` and `TestCommand_MergeScenario` are tier1; every other listed test is tier0.
`TestLoadMotifConfig` is a new tier0 table test in `motif_test.go`, beside `jacquard_test.go`, with rows for a hub `motif.yaml` value, a local override, a refused advisor shape and a refused negative `discussion.max_bounces`; it adds about 0.3 s.
`TestLoadConfig_WarnsOfADiscussionBlockInLoom` is a new tier0 test (D5) whose board dir holds `loom.yaml` and `motif.yaml` bases and whose worktree `loom.yaml` holds `discussion: {max_bounces: 1}`: the load succeeds, `cfg.Discussion.MaxBounces` holds the `motif` template value 2, and a `logcapture.Capture` buffer holds one warning naming `discussion` and `lym config reconcile --apply`.
It is a top-level test, not a row of `TestLoadConfig_Loads`, and never calls `t.Parallel`: `logcapture.Capture` repoints the process-global logger, which a parallel row would share with its siblings.
`TestLoadConfig_Refuses` gains a row with the same board bases and a `loom.local.yaml` holding `discussion: {max_bounces: 1}`, refused naming `motif.discussion.max_bounces` and `lym config reconcile --apply`.
`TestDiscussionTable`, `TestPlanTable`, `TestPartsTable` and `TestPartsPlanTable` assert model keys in `motif` and `jacquard`, and `TestLoadTapestryConfig` seeds and asserts `jacquard` (acceptance).
`TestMoveSettings` gains rows: a block `{tapestry: {plan: {max_bounces: 1}}}` becomes `{jacquard: {plan: {max_bounces: 1}}}` with one moved line; `{loom: {discussion: {max_bounces: 1}, code: {max_bounces: 2}}}` moves the discussion leaf to `motif` and keeps `loom.code`; a scalar `{loom: {discussion: opus, discussion_max_bounces: 2}}` lands at `motif.discussion.model` and `motif.discussion.max_bounces`; an old leaf whose `motif` leaf is set is dropped with the new value kept.
`TestReinterpretJacquardBlocks` gains a row whose `tapestry` recipe block holds a `motif` module: the derived `jacquard` block holds no `motif`; the row with a `loom.discussion` still holds.
The new rows add under 0.5 s; with `TestLoadMotifConfig` the card adds about 1 s to one tier0 run.

**ImpactSummary:** Renames two config modules across loomengine, configreg's registry and block move, runprofile's template, every reader, both recipes and every test naming an old key; `AutonomyForcedSetting`, `askParentSetting` and `baseParentSeat` re-signed with every caller listed.
