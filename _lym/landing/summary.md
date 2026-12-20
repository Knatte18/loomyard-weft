# Replace narrow loom and plan tests with table tests and broad flows

The test code has outgrown the production code.
This cuts the tests of `loomcli`, `planparser`, `planglyph`, `loomrecipe`, `loomengine` and `burlerengine`
to table tests of pure rules and a few broad flows, following the earlier cut of the fabric engine's tests.
Verbs, recipes, parsers, validation, prompts and review rounds behave as before.

Two decisions move out of I/O-driven code into pure functions, each with a table test:

- `internal/burlerengine/conclude.go`: `concludeHalf` holds the precedence of a review or fix half's endings.
  `concludeReview` and `concludeFix` read the facts, call it and act on the answer.
- `internal/planglyph/gitquery.go`: `gitQueryError` classifies a quarry query that ran git, for both `Delta` and `EncloseAt`.
  A captured git failure still outranks quarry's answer and stays outside `ErrQuarryUnavailable`.

Each package's tests share one rig.
`planglyph`'s tier1 tests become one flow over a real repository and one hostile-git test.
The tests, fixtures and docs rows that named moved or removed tests are updated.

## Figures

Each cell is before → after.
Before is the merge base; both cost measurements ran on the same host, with no merge from the parent branch in between.

| Package | Test lines | Top-level tests | tier1 git calls | tier1 processes |
|---|---|---|---|---|
| `loomcli` | 39891 → 36437 | 322 → 249 | 5058 → 5020 | 5065 → 5027 |
| `planparser` | 9456 → 7157 | 124 → 70 | no tier1 test | no tier1 test |
| `planglyph` | 8999 → 8786 | 107 → 94 | 1211 → 915 | 1211 → 915 |
| `loomrecipe` | 6839 → 5444 | 82 → 42 | no tier1 test | no tier1 test |
| `loomengine` | 6064 → 4660 | 51 → 25 | no tier1 test | no tier1 test |
| `burlerengine` | 8136 → 7092 | 66 → 26 | 0 → 0 | 1 → 1 |

`builderCallCap` stays 222, the count of builder call sites in `internal/loomcli`.

## To check by hand

- A status commit pathspec must not name a record directory that holds only empty directories.
  Check that the "only empty record directories" row of `TestStatusCommitPathspec`
  (`internal/loomcli/wiring_commitstatus_test.go`) holds that case.
- The removed-test lists below: each deleted test against the row or flow named as holding its rule.

## Removed tests

Each entry reads "removed test → what holds its rule now", or says why no row is needed.

### `internal/loomcli`

Decision, halt, circling and validate verbs:

- `TestDecisionVerb_CommitFailureNamesWayForward` → the two "commit failure" rows of `TestDecisionVerb_Refusals`.
- `TestDecisionVerb_CopiesRecordToBoard` → the four board rows of `TestDecisionVerb_AppendsAndCommits`.
- `TestDecisionVerb_AheadAlignLabel` → `TestDecisionVerb_Refusals/ahead-align label through the flags`;
  the recording case is the tier1 flow step `readsAheadAlignStep`.
- `TestDecisionNoticeOpening_NamedByParentDirective` → no row; it pinned stencil wording.
- `TestDecisionCalls_RefreshEveryStoredRecord` → the first five rows of `TestDecisionCalls_BoardCopy`.
- `TestDecisionStoreVerb_TakesTheDecisionLock` → `TestDecisionCalls_BoardCopy/StoreTakesTheLockAndReleasesItAfterTheCopy`
  and `/StoreLockFails_RefusesWithTheRetryWay`.
- `TestDecisionCalls_RefusedOnAFiledRaddleRun` → the three `...OnAFiledRaddleRun` rows of `TestDecisionCalls_BoardCopy`.
- `TestWriteHaltNote_NamesAnomalyProducerReasonAndHistory` → anomaly kinds in `loomengine` `TestClassifyHalt`;
  the writing in `TestLoomAfterInterrupt_WritesTheHaltNoteAndNoReflection`, `TestLoomPostRun_HaltNotes`
  and `TestStep_HaltWritesTheHaltNoteAndNoReflection`; the note's layout lines hold no row.
- `TestLoomAfterStep_WritesNothing` → renamed `TestLoomAfterStep`.
- `TestLoomAfterStep_UnwritableFrictionDirectory_StillReturnsAStatus` → a subtest of `TestLoomAfterStep`.
- `TestStep_EscalationHaltSkipsReflectionAndKeepsBothNotes` → `TestStep_HaltWritesTheHaltNoteAndNoReflection/EscalationKeepsBothNotes`.
- `TestStep_ProducerErrorWritesTheHaltNoteAndNoReflection` → renamed `TestStep_HaltWritesTheHaltNoteAndNoReflection`.
- `TestCirclingVerb_AcceptsFinalizeFixReviewHalt`, `TestCirclingVerb_AnswersALateAcceptOnASettledRound`
  → subtests of `TestCirclingVerb_AcceptsWithoutABouncerRecord`.
- `TestValidatePlanCmd_InformationalFindingsSurfaceOnSuccess`, `..._QuarryUnavailableNamesQuarry`,
  `..._ModeFlagsAreExclusive`, `..._ReworkReportsFindingsForFirstCardMismatch` → rows of `TestValidatePlanCmd`.
- `TestValidatePlanCmd_Overlay`'s `--require-approved` and `--lens-review` rows
  → its "--overlay with --rework is refused before stdin is read" row.
- `TestParentLockWaiting`, `TestPushLockWaiting` → `TestLockWaiting`.
- `TestGateFixerRecordsDir` → the opening assertion of `TestRowVisitDir`.
- `TestAmendsPlanDuringWebster_KeepsDoneBatches` → no row; it guarded an untraced incident and passed on its own merge base.
  Its plan rule is in `loomshed` `gates_test.go` (`DoneCardCreateThatExistsPasses`, `PendingCardIsStillChecked`).

Driver start, bootstrap, prompt and resume:

- `TestMustUseLLMDriverArm` → rows of `TestRunDriverSpawnAndWait_GoArm` and `..._LLMArmPutsADriverToWork`.
- `TestStartLLMDriverArm` subtests → dead corpse: `..._LLMArmPutsADriverToWork`;
  starter and corpse-removal errors: `..._LLMArm_ReleasesLockOnFailure`.
- `TestRunDriverSpawnAndWait_LiveRetiringDriverIsRemovedThenReplaced`, `..._LLMArm_NeverConsultsTheRunLockHandshake`,
  `..._SpawnVouchesForTheResume`, `..._LiveParkedDriverIsResumedNotSpawned`, `..._DeadDriverWithStaleMarkerRemovesItAndSpawns`
  → rows of `TestRunDriverSpawnAndWait_LLMArmPutsADriverToWork`.
- `..._ResumeNeverReadyRefusesAndKeepsMarker`, `..._ARefusedResumeLineCarriesItsKindAndKeepsMarker`
  → `TestRunDriverSpawnAndWait_ARefusedResumeLineKeepsTheMarker`.
- `..._MidMerge_SpawnRefusals` (renamed), `..._MidMerge_ProbeErrorRefuses` → `TestRunDriverSpawnAndWait_MidMerge_Refusals`.
- `..._MidMerge_LiveWorkingDriverNotProbed` → `TestRunDriverSpawnAndWait_LiveDriverWithoutParkMarker`.
- `TestStartCmd_ReachesSpawnWatchdogWithHubAndTmuxPath` → no row; it called only its own stub.
  The smoke tier's bootstrap lifecycle test asserts the call.
- `TestBootstrapVerb` → `TestStartParkWaiter_FollowsTheNoWaitFlag`.
- `TestFindStatusStrand` → `TestResolveStatusStrandAction` and `agentname` `TestMatches`.
- `TestDispositionForHandshake` → `TestAwaitRunLock`.
- `TestStatusStrandAddSpec`, `TestStatusStrandSpec_TitlesTheWindowWithTheRunsHandleAndRecipe`, `TestStatusWindowTitle`
  → `TestStatusStrandSpec`.
- `TestBootstrapStage_ConstantsAreDistinctAndZeroValued` → no row; the stages' meaning is `TestStepKindForBootstrapStage`.
- `TestSeedAndCommitBootstrap_SecondCallDoesNotDivergeOnErrSeedExists` → no row; it never reached the write it named.
- `TestLoomSeedFor_WriteSeedIsIdempotent` → renamed `TestLoomSeedFor`; a second write is `shedrun` `TestWriteSeed_ReadSeed_RoundTrip`.
- `TestReedDriverPaneProbe_Strands_ReturnsStatusStrands` → no row; a delegation with no rule.
- `TestDriverPrompt_ParentNotifyRuleFollowsWatched` and `TestDriverPrompt`'s derived command entries → rows of `TestDriverPrompt`.
- `TestNewDriverReportRand_ProducesFourHexChars`, and `TestDriverReportPath`'s subtests → assertions of `TestDriverReportPath`.
- `TestDriverResumeLine` → the success rows of `TestResumeParkedDriver`.
- `TestDriverSpec`'s per-field subtests → one whole-spec equality.
- `TestResumeVerb_FailedDeliveryNamesResume` → a row of `TestResumeVerb`.
- `TestResumeVerb/dead driver strand...` wording → `loomcore` `TestNoLiveDriverRefusal/ADeadStrand`.
- `TestStepEnvelope_NextInterruptPolicyMatchesTable` → `loomshed` `TestInterruptPolicyFor`
  and `shedverbs` `TestStepCmd_InterruptPolicyThreading`.

Wiring:

- `TestWire_DarnRecipe` (renamed), `..._SamplerRecipe`, `..._DriftExpectPlanReading`, `..._EverySeamFilled`, `..._BeamRecipe`
  → `TestWire_RecipeSeams`; the beam test's empty `Pawl.Slug` check holds no row.
- `TestWire_DefaultConfig` subtests → its "path fields match the accessors" and "seams beside the env are filled" rows,
  `TestWireLightweight_FillsThePathsWithoutLoadingAnyConfig` and `TestWire_RecipeSeams`.
- `TestLoomRerouteCapWayForward_IsRowNeutral` → no row; it pinned a constant's words.
- `TestLoomRerouteCapWayForward` → `shedengine` `TestRun_RerouteCapHaltsOnFourthRerouteAndResumeGrantsThreeMore/told way forward`;
  the clause's words hold no row.
- `TestDependencyAwaitDeps_StuckCount` → `loomcore` `TestStuckCount`; the status-entry mapping holds no row.
- `TestSurfaceBeamUpWarnings` → `loomcore` `TestBeamUpWarningLine` and `TestRunBeamUpStep`.
- `TestDriftDeps_CarryTheDecisionRecord`, `..._BuildTheJudgesParentSeat` → `TestDriftDeps_CarryTheRecordAndTheJudgesParentSeat`.
- `TestLoomArbiterSeam_JudgesFirst`, `..._BudgetEscalation` → subtests of `TestLoomArbiterSeam`.
- `TestHardenLiveArgs`, `TestHardenLiveKey` → `TestHardenLiveGate`.
- `TestReadBoardEntry/AnEntryTheBoardLacksIsRefusedWithItsWayForward`
  → `TestHardenCampaign_EntryRefusesAnEntryTheHubsBoardLacks`.
- `TestStatusCommitPathspec` empty-directory, non-directory and archive-sibling rows → `shedrun` `TestHoldsFile`,
  and the new "only empty record directories" row.
- `TestStatusCommitPathspec/settle records` → `/settle records and the stop record`.
- `TestStatusCommitPathspec/rework round, review file and drive report`
  → its segment-directory, friction-note and drive-report rows; the order is `loomcore` `TestStatusCommitPathspec`.

Verbs, predicates and hub flows:

- `TestResolvePersistentPreRun_SkipsSlugGroups` (renamed), `TestCommand_StartVerbCarriesParent`,
  `TestCommand_GroupGuard_NoGitRepoNeeded`, `TestGenericVerbs_AcceptOptionalRunIDPositional` → `TestCommand`.
- `TestLoomVerbHelp_NamesBothSeedingRoutes` → no row; static help wording.
- `TestPauseCmd_BareLoomPauseRefusesNamingBothWaysForward` → `TestVerbRefusals/Pause_BareNamesBothWaysForward`.
- `TestSpecFor_ScratchAndFrictionDir` (renamed), `TestSpecFor_RestepHold`, `TestSpecFor_FillsRunIdentityForSelf`
  → `TestSpecFor`.
- `TestCommitRecordsVerb_Success`, `..._ErrorEnvelopes` → `TestCommitRecordsVerb`; the re-run over fresh stubs repeated a row.
- `TestPRContinueVerb` subtests → rows of the same names.
- `TestSamplerDoneVerb` read-failure rows → `TestSamplerDoneVerb/a row read failure is an error envelope`.
- `TestPrePushCheckGuard` rows `ActiveParentBranchFastForward`, `StoppedOwnBranch`, `OwnedElsewhereNoSubject`
  → `ActiveParentBranchNoticePostedOncePerTip`, `StoppedNamesOnlyTheStoppingOwnBranch`, `NoticePostFails`.
- `TestPrePushCheckGuard/AlreadyPaused`, `/PauseFails` → `loomcore` `TestPushPauseNotices` and the `StoppedShared*` rows.
- `TestPrePushCheckWiredIntoDeps` → `TestPrePushCheckGuardedSeams/PushTask_StoppedCheck`.
- `TestResolveLandingParent` → `Landing_*` rows of `TestResolveParentBranch`.
- `TestSeedSlug` → no row; an identity function.
- `TestEnsureFrictionDirAfterSeed` subtests that asserted only a return, or only `friction.EnsureDir` → no row.
- `TestLandingDeps_MarkTaskDone_SetsStatusDone`, `..._UnknownSlugIsError` → rows of `TestLandingDeps_MarkTaskDone`.
- `TestConflictSessionStopper` live-strand rows → `/every live conflict strand is stopped`.
- `TestStartAndResume_RefuseARunOwnedElsewhere/*/AdoptSubjectRootNamesRoot` → `/OwnedElsewhereRefusesBeforeTheBootstrapLock`.
- `TestStatusCmd_EnvelopeKeySet/ReinvokeForAnotherRow` → `loomshed` `TestInterruptPolicyFor/writer reinvoke`
  and the `HandbackForWeave` row.
- `TestWatchRows_TellsParentOncePerVisit`, `..._NoticeNeverStopsTheCall`, `..._UnknownRowNamesTheRecipeRows`
  → subtests of `TestWatchRows`.
- `TestPullRequestDeps_RecordChangesWatchesTheRunsPullRequestRecord`
  → `TestWatchFileChanges/ThePullRequestWaitWatchesTheRunsRecord`.
- `TestPRReviewGateFailureMail` → `TestNoticeFamily_OverAPairHub/PRReviewGateFailureMail`.
- `TestNoticeSeams_StampTheNoticesTheyPost` → three steps of `TestNoticeFamily_OverAPairHub`;
  the stamp's format is `orchcli`'s own.
- `TestSeedAndCommitBootstrap_PinsStencilsOnTheFirstSeedOnly`
  → `TestLoomVerbsOverABadReedPair/step pins the stencils on a run's first seed only`.
- `TestLoomResumeRefusesWithoutLiveDriverAndBootstrapHealsAnOriginRecord`
  → `TestLoomResumeReconcilesThenRefusesWithoutALiveDriver` and
  `TestLoomVerbsOverABadReedPair/step commits an origin record a crash left untracked`;
  the refusal's words are in `loomcore/driverstrand_test.go`.
- `TestParentPush_HeldLandingsSettleWithTheirDoneWrites`, its pruned-entry and record-again steps → `runpusher`'s own rules.
- `TestResolveRunID_RefusalNamesEveryExistingRunID`, `..._StatusFilePresentWithNoSeedTakesTheSameRefusal`
  → rows of `TestResolveRunID`.
- `TestWriteParkMarker_CreatesDirAndHoldsReportPath` → `TestLoomPark/a clean commit writes the marker and returns nil`.
- `TestObserveEntry_GotoIsNotACrashResume` → `shedengine` `goto_test.go` and
  `TestNoteCrashResumeAtEntry_WritesNoNote/StateNotRunning`.
- `TestObserveEntry_ConsumesHandoffVoucherIntoObservation`
  → rows of `TestStep_CrashResumeNoteFollowsTheHandoffVoucher` and `TestConsumeHandoffVoucher`.
- `TestGateCallSource` → `TestLandingDeps_VerifyCommandReadsPlanAtCallTime`; the unknown-key refusal is `gateslot`'s own.

### `internal/planparser`

"Row `x`" is a `TestValidate_Findings` subtest named `x/...`; "golden" is `TestValidate_GoldenFixture_ZeroFindings`.
The tests below named `TestValidate_*` were in `validate_test.go`.

- `FormatAndApproval` → rows `format-unrecognized`, `plan-unapproved`, golden.
- `FormatAndApprovalOrder` → row `plan-unapproved`.
- `UnrecognizedLanguageSilencesEveryAlphabetGatedCheck` → row `plan-language-unrecognized`.
- `IndexFileMismatch`, `IndexFileMismatch_FirstCard` → rows `index-file-mismatch`, golden.
- `CardTypeMissing` → row `card-type-missing`, golden.
- `CustomNotAlone` → row `card-custom-not-alone`, golden.
- `CardRetiredLabel` → row `card-retired-label`.
- `CardPathMalformed` → rows `card-path-malformed`, golden.
- `RenameFormat` → row `rename-format`.
- `HandleConsistency` → rows `handle-dangling`, `handle-collision`, golden.
- `HandleMalformed` → rows `handle-malformed`.
- `RenamePairShape` → rows `rename-to-not-handle`, `rename-from-not-glyph`, golden.
- `RenameMechanicMissing` → rows `rename-mechanic-missing`, golden.
- `RenameLeavesTest` → rows `rename-leaves-test`.
- `CardMissingField`, `CardFieldEmpty`, `CardFieldOverlap` → rows of the matching `card-*` names, golden.
- `UsesLaterTarget` → rows `uses-later-target`.
- `AfterEntries` → rows `after-card-unknown`, `after-card-not-earlier`.
- `RedundantPackageTarget`, `ResignNotMember`, `ImpactSummaryMultiline`, `BareSymbolTarget`, `DirectoryTarget`,
  `GlyphMalformed`, `PathMissing`, `CardNumbering`, `CommitSubjectMismatch` → rows of the matching names, golden.
- `ProsaSymbolTarget` → rows `prosa-symbol-target`, golden.
- `VerifyNestedModule`, `VerifyPackageMissing`, `VerifyModuleWide` → rows of the matching `verify-*` names.
- `LanguageMismatch` → rows `plan-language-mismatch`.
- `LanguageRecognized` → rows `plan-language-unrecognized`, golden.
- `RenameNamespacePair` → rows `rename-namespace-pair`.
- `CustomCardBoundByGenericChecks` → the Custom-card rows of the generic checks.
- `RootFilenameCanonicalizesEndToEnd` → `TestValidate_Findings/root filenames canonicalize to self glyphs`.
- `PatternEntryLineCap` → rows `pattern-entry-line-cap`.
- `PartScope` → the part-scope rows of `handle-dangling`, `handle-collision`, `part-spot-target`
  and "a reparsed plan keeps the scope"; a spot target without a scope holds no row.

Renumber, rewrite, approve and amend cases are rows of `TestPlanRewrites` in `renumber_test.go`:

- `TestRenumber`, `..._RewritesCardIDs`, `..._CardIDRewriteFailureReversed`, `..._Refusals`, `..._IOFailureReversed`
  → the insert, remove and refusal rows.
- `TestRestoreRenumber` → the "restore:" rows.
- `TestRewriteRefs_*` → the "rewrite:" rows.
- `TestSetApproved` → the "approve:" rows.
- `TestAppendAmendment_*` → the "amend:" rows.

Others:

- `TestPlanGlyphLanguage` → `TestPlanLanguage_NamesARowByItsNameOrItsGlyphAlphabet`.
- `TestCardID` → the `after-card-*` rows.
- `TestShippedGlyphAlphabets_AreOnesQuarryParses` → quarry's own answer.

### `internal/planglyph`

- `TestGlyphChain_Delta`, `..._UnreferencedHandle`, `..._ReworkGenerations`, `..._RedundantPackage`,
  `..._CallerCoverageTyped`, `TestEncloseAt` → steps of `TestGlyphChain_OverOneRealRepository`.
- `TestRealGitDelta` → its "delta and drift over real commits" step;
  the planted-program case is in `TestHostileGit_RunsNoPlantedCodeAndIsNoQuarryOutage`.
- `TestGitThatGivesNoAnswerIsNoQuarryOutage` → the stand-in rows of `TestHostileGit_RunsNoPlantedCodeAndIsNoQuarryOutage`.
- `TestCreateFindings_AmbiguousIsAlreadyExists` → the "ambiguous" rows of `TestCreateFindings_ResolvedTargets`.
- `TestBindHandles_SubstitutionReachesCardOutsideTheCompletedBatch`
  → `TestBindHandles_MatchedHandleRewritesDeclaringAndReferencingCard`.
- `TestBindHandles_PartialMatchOnOneCardMismatchesAndRewritesNeither`
  → a row of `TestBindHandles_CountMismatchRewritesNothing`,
  which is `TestBindHandles_OtherPackageMatchStillCountsTowardMismatch` renamed.
- `TestBindHandles_RenameFileSidePairIsNotAHandle` → a row of `TestBindHandles_ZeroHandleCardNoFindingNoWrite`.
- `TestScopeGuard_DeletedAndModifiedAlsoChecked`, `..._EmptyDeltaNoFindingsNoPanic`,
  `..._RenamedPairOutsideTargetsIsReported`, `..._RenamedPairInsideTargetsIsNotReported`
  → rows of `TestScopeGuard_SymbolCoverage`.

### `internal/loomrecipe`

- `TestNewDarn_RowsMatchTheDarnTable`, `TestPawlRecipe`, `TestHardenerRecipe`, `TestRaddleRecipe`, `TestSamplerRecipe`,
  `TestTapestryBlocks`, `TestMotifRecipeRunsAlone`, `TestArrasRecipeRunsAlone`, `TestRowNames_FollowEachRecipesRowOrder`
  → rows of `TestRecipeVariants`.
- `TestRecipe_StructuralCheckHasNoFindings`, `..._FinalizeDeclaresNoReroute`, `..._PRReviewDeclaresNoReroute`,
  `..._WebsterReroutesToPlanReview`, `TestShippedRecipe_ClusterExcludesAgreesWithPartnerFan`,
  `TestShippedRecipes_FanSettingsAgreeWithinSegment`, `TestShippedRecipes_LanguageSkillsOnCodeRounds`,
  `TestDecisionSwitches_SetOnTheRowsThatAskTheParent`, `TestNoGatedRowAuthorizesForkSubagents`,
  `TestWebsterRoundCarriesNoGateKey`, `TestNew_RoutingGraphIsClean`, `TestBouncerRowsCarryOverTheirOwnSegment`,
  `TestReviewSegmentRolePrefixesNameTheirPerch` → rows of `TestShippedRecipeRules`.
  Self-tests of old rule functions among them guarded past findings with no kept break.
- `TestSequence_FullRunBlocksAtPRReview`, `..._DiscussedEntryPassesOverMotif`, `..._PlanSplitRunsThePartsRows`,
  `TestNew_PassesShedValidation` → `TestSequenceFlow`.
- `TestResume_DoesNotRestartAtRowOne`, `..._CrashRecoveryRecallsUnconditionally` → `TestResumeFlow`.
- `TestResume_PauseStopsAtBoundaryAndClearsFlag` → no row; `shedengine`'s own answer.
- `TestResume_DiscussionWriteRespawnsRatherThanReportDoneOffFileExistence`, `..._LiveMatchingRunAttachesInsteadOfRespawning`
  → `shedadapters` `TestMultiLLMProducer_ProbesBeforeArchiving`.
- `TestBounceRouting_*`, `TestEscalation_*`, `TestReviewBudget_*`, `TestZeroBudget_BouncerSettlesAtOnce`
  → rows of `TestEscalationAndReviewBudgetFlow`.
- `TestPlanSplitRows` → `TestSequenceFlow` and `TestRecipeVariants/tapestry`.
- `TestNew_ShapeMatchesRecipe` → `TestRecipeVariants/tapestry`, `TestShippedRecipeRules`
  and `TestEscalationAndReviewBudgetFlow`.
- `TestNew_MissingLandingClosureReturnsError` → `TestNew_ConstructionFailureNamesOffendingRow/a missing landing closure`.
- `TestNew_FinalizeIsARealProducer` → `TestRecipeVariants/tapestry`.
- `TestCoverageGuard_EveryDirectionFailsOnItsOwnTrigger` → no row; it ran no code of the guard.

### `internal/loomengine`

- `TestLoadMotifConfig`, `TestLoadTapestryConfig`, `TestLoadConfig_NotInitialized`
  → `TestLoadConfig_Loads`, `TestLoadConfig_Refuses` and `TestResolveModelsAndTimeouts`.
- `TestLoadConfig_Loads` and `..._Refuses` dropped rows (layering, retired keys, guarded keys) → `configengine`'s own answer.
- `TestResolveDriver*`, `TestResolveReview*`, `TestCap*`, `TestResolveJudge`, `TestResolveReviewAndJudge_MalformedSpec`
  → rows of `TestResolveModelsAndTimeouts`.
- `TestDiscussionTable*`, `TestRaddleTable`, `TestRaddleModeAt`, `TestPartsTable`, `TestPartsPlanTable`, `TestPlanTable`
  → rows of `TestSeatTables`.
  Equalities with `planparser` and `partsparser` path values became under-anchor checks;
  a static sentence pin and a check of a test helper are gone.
- `TestIsArbiterStrand`, `TestSettlementEventDraft`, `TestSettleEventDraft`, `TestArbiterAttempts`,
  `TestReadArbiterVerdict`, `TestArbiterAppliedAndMarkerRemoval`, `TestArbiterPaths` → rows of `TestArbiterRecords`.
- `TestSetDiscussionAdvisors_LoadsBack` → a `TestLoadConfig_Loads` row; the write is `configengine`'s own.
- `TestLoomReviewsDir` → `TestDiscussionPaths`.
- `TestPriorPlanBlock_RendersHeadingArchiveAndBullets` stays, without its heading-wording assertion.

### `internal/burlerengine`

`review_test.go` and `fix_test.go`; rows are subtests of `TestEngine_ReviewFixAndResume` unless named otherwise:

- `TestEngine_Review_TableShape` → `review seat`.
- `TestEngine_Review_Outcomes` → `review seat`, `accepted review and its fix`, `run errors`, `TestConcludeHalf`,
  `TestParseCurrentReview`, `TestAuditClusterRound` and `TestCheckReviewRound`;
  timeout and API-error cases are the shuttle's own classification.
- `TestEngine_Review_DigestIsTheAcceptedBytes` → `accepted review and its fix`.
- `TestEngine_ProbeReview_And_ResumeReview` → `probe and resume the review`.
- `TestEngine_Fix_TableShapeAndFiles` → `fix seat`.
- `TestEngine_Fix_Outcomes` → `fix work`, `accepted review and its fix`, `run errors`, `TestConcludeHalf`
  and `TestCheckFixerReport`; the timeout case is the shuttle's own classification.
- `TestEngine_ProbeFix_And_ResumeFix` → `probe and resume the fix`.
- `TestEngine_AssistSeat`, `TestEngine_Review_AssistedRound`, `..._AssistantPromptFollowsItsFan`,
  `..._AssistantThatDoesNotStart`, `TestEngine_ProbeReview_AssistantSeat`
  → `assisted round`, and the `assistReportRows` rows of `TestParentAskAndAssistRecordMoves` for the gate-failed ending.

Prompt tests (`prompt_test.go`, `parentseat_test.go`, `template_test.go`) → rows of `TestComposePrompt_FillsAndFragments`:

- `TestFixWork_Rerun`, `TestComposeFixPrompt_TargetInstructions`, `..._Conditions`, `TestParentRulesBlock`,
  `TestComposeReviewPrompt_AssistRules`, `TestEngine_HalvesRenderEngineBlocksForTheirOwnEngine`,
  `TestComposePrompt_FocusDirective`, `..._MinimalProfile`, `..._ParentDirective`, `..._FixScope`, `..._ToolUse`,
  `..._PriorRounds`, `..._ClusterRules`, `..._FrictionDirective`, `..._ReadsEditedStencilFromDisk`,
  `..._RendersEngineBlocksForTheHalfsEngine`.
  The focus warning subtests stay covered by `TestWarnIfFocusMarkerAbsent`.
- `TestTemplate_FillsWithAllMarkers`, `TestTemplate_OptionalDirectives` → the missing-marker and empty-optional rows;
  their other cases pinned markers.

Record tests (`parentreview_test.go`, `parentask_lookup_test.go`) → rows of `TestParentAskAndAssistRecordMoves`:

- `TestClearParentAsk`, `TestParentAsks_RecordAndMoveForward`, `TestAnswerParentAsk`, `..._FailedWriteAtDeadline`,
  `..._RacingTheDeadline`, `TestParentAskRecord_RoundAsk`, `..._LatestLookups`, `TestEndParentAsk`,
  `TestSettleParentAsk`, `TestParentAsks_KeptCopies`, `TestKeepAssistReports`, `..._MissingLenses`.
- `TestAssistCopyPath` → the copied rows, which assert the copy's literal name.
- `TestReadParentReport` → the answered rows; a missing report is `TestParentCoverageGateEntry_Gate`'s error row.

## Merge danger

**Door:** two-way
**Blast radius:** burlerengine
