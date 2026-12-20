# Test cut figures

Test lines are `wc -l` over the package's `*_test.go` at the merge base `1775c4d8e`.
Top-level tests are the `func Test` declarations of those files other than `TestMain`.
The `tier1` figures are the rows of the whole-package call that started at 2026-12-19T17:09:58+01:00.

## Before

| Package | Test lines | Top-level tests | tier1 git calls | tier1 processes | Measured | Host |
|---|---|---|---|---|---|---|
| `internal/shedadapters` | 18051 | 191 | 0 | 2 | 2026-12-19T17:10:00+01:00 | septim |
| `internal/loomshed` | 12046 | 97 | 892 | 892 | 2026-12-19T17:10:00+01:00 | septim |
| `internal/shedrecipe` | 9696 | 120 | 16 | 16 | 2026-12-19T17:10:00+01:00 | septim |
| `internal/shedengine` | 9289 | 169 | 2226 | 2226 | 2026-12-19T17:10:00+01:00 | septim |
| `internal/shedverbs` | 8034 | 98 | 138 | 151 | 2026-12-19T17:10:00+01:00 | septim |
| `internal/sheddriver` | 5602 | 40 | 0 | 1 | 2026-12-19T17:10:00+01:00 | septim |

## After

Test lines and top-level tests are counted as above, on the tree of `032493c3d`.
The `tier1` figures are the rows of the whole-package call that started at 2026-12-20T10:13:31+01:00.

| Package | Test lines | Top-level tests | tier1 git calls | tier1 processes | Measured | Host |
|---|---|---|---|---|---|---|
| `internal/shedadapters` | 14349 | 134 | 0 | 2 | 2026-12-20T10:13:47+01:00 | septim |
| `internal/loomshed` | 10424 | 80 | 713 | 713 | 2026-12-20T10:13:47+01:00 | septim |
| `internal/shedrecipe` | 8107 | 78 | 16 | 16 | 2026-12-20T10:13:47+01:00 | septim |
| `internal/shedengine` | 5963 | 81 | 1853 | 1853 | 2026-12-20T10:13:47+01:00 | septim |
| `internal/shedverbs` | 6535 | 71 | 110 | 123 | 2026-12-20T10:13:47+01:00 | septim |
| `internal/sheddriver` | 4800 | 28 | 0 | 1 | 2026-12-20T10:13:47+01:00 | septim |

## Deleted tests

### internal/sheddriver

Run before the cut, stderr: `redundancy: internal/sheddriver (41 tests)`.
Candidates, each with its covering tests, removable and contained module-wide:

| Test | Covering tests | Removable | Contained module-wide |
|---|---|---|---|
| `TestWakeRestarts` | `TestGoDriver_WakeRestoresNoLymBound` | yes | yes |
| `TestGoDriver_BoundedRowsSettleOnceThenHandBack` | `TestGoDriver_Settle`, `TestGoDriver_HandBackClassOfAStop`, `TestGoDriver_FailedBoardSyncHandsBackWithNoRestep`, `TestGoDriver_WakeRestoresNoLymBound`, `TestDecideDrive` | yes | yes |
| `TestGoDriver_ThirdAgentFailureAtARowIsAKnockOff` | `TestGoDriver_Settle`, `TestGoDriver_FailedBoardSyncHandsBackWithNoRestep`, `TestGoDriver_WakeRestoresNoLymBound`, `TestGoDriver_BrokenHaltStores`, `TestGoDriver_RestartKeepsARecordedEscalationClass`, `TestDecideDrive` | yes | no |
| `TestGoDriver_WakeRestoresNoLymBound` | `TestGoDriver_BoundedRowsSettleOnceThenHandBack`, `TestGoDriver_HaltCountCountsEarlierStops` | no | yes |
| `TestCountAtRow` | `TestGoDriver_Settle` | yes | yes |
| `TestGoDriver_RepeatedFailedHandBacks` | `TestGoDriver_BrokenHaltStores`, `TestGoDriver_RestartKeepsARecordedEscalationClass` | yes | yes |
| `TestGoDriver_HaltCountCountsEarlierStops` | `TestGoDriver_BrokenHaltStores`, `TestGoDriver_WakeRestoresNoLymBound` | yes | yes |
| `TestGoDriver_RestartAtABlockedStop` | `TestGoDriver_BrokenHaltStores`, `TestGoDriver_Settle`, `TestGoDriver_RestartKeepsARecordedEscalationClass` | yes | yes |
| `TestStopKeyOf` | `TestConsumeTacklerAttempt` | yes | yes |

Run after the cut, stderr: `redundancy: internal/sheddriver (28 tests)`.

| Test | Covering tests | Removable | Contained module-wide |
|---|---|---|---|
| `TestWakeRestarts` | `TestGoDriver_BoundedRowsSettleOnceThenHandBack` | yes | yes |
| `TestCountAtRow` | `TestGoDriver_Settle` | yes | yes |

Both are kept: `TestWakeRestarts` is a rule table, and `TestCountAtRow` holds the halt-counting rules no flow asserts.

Deleted:

- `TestDriveNotices`: wording pin; `TestGoDriver_Settle` holds who is notified at which stop.
- `TestStopKeyOf`: `TestConsumeTacklerAttempt` holds the stop key.
- `TestTacklerPrompt`: wording pin; the filled values are asserted in `TestTacklerCall_SpawnPath`.
- `TestTacklerSpec`: the launch spec fields are asserted in `TestTacklerCall_SpawnPath`.
- `TestGoDriver_FailedBoardSyncHandsBackWithNoRestep`: a row of `TestGoDriver_BoundedRowsSettleOnceThenHandBack`.
- `TestClassOf_GateParentStuckIsARunQuestion`: a row of `TestGoDriver_HandBackClassOfAStop`.
- `TestGoDriver_ThirdAgentFailureAtARowIsAKnockOff`: the third-launch row of `TestGoDriver_BoundedRowsSettleOnceThenHandBack`.
- `TestGoDriver_WakeRestoresNoLymBound`: the wake row of `TestGoDriver_BoundedRowsSettleOnceThenHandBack`.
- `TestGoDriver_RepeatedFailedHandBacks`: `TestCountAtRow`, and the knock-off row of `TestGoDriver_BoundedRowsSettleOnceThenHandBack`.
- `TestGoDriver_HaltCountCountsEarlierStops`: the wake and third-launch rows of `TestGoDriver_BoundedRowsSettleOnceThenHandBack`, and the dead-driver row of `TestGoDriver_HaltIdentityAndStores`.
- `TestGoDriver_RestartAtABlockedStop`: the open-stop and closed-stop rows of `TestGoDriver_HaltIdentityAndStores`.
- `TestGoDriver_RestartKeepsARecordedEscalationClass`: the escalation row of `TestGoDriver_HaltIdentityAndStores`.
- `TestGoDriver_PreconditionHalt`: the two precondition rows of `TestGoDriver_HaltIdentityAndStores`.

`TestGoDriver_BrokenHaltStores` is renamed `TestGoDriver_HaltIdentityAndStores`.

### internal/shedrecipe

Run before the cut, stderr: `redundancy: internal/shedrecipe (107 tests)`.
Candidates, each with its covering tests, removable and contained module-wide:

| Test | Covering tests | Removable | Contained module-wide |
|---|---|---|---|
| `TestLifecycleEntries_HappyPath` | `TestEveryEntry_Construction` | yes | yes |
| `TestLifecycleEntries_RejectsEmptySlug` | `TestEveryEntry_Construction` | yes | yes |
| `TestLifecycleEntries_RejectsBadScratchDir` | `TestEveryEntry_Construction` | yes | yes |
| `TestLifecycleEntries_RejectsNilSeams` | `TestEveryEntry_Construction` | yes | yes |
| `TestInnerRunEntry_NilNowIsAccepted` | `TestEveryEntry_Construction` | yes | yes |
| `TestBouncerEntry_HappyPath` | `TestBouncerEntry_ApproveSeam` | yes | no |
| `TestBouncerEntry_ArtifactPathsResolveUnderAnchorPath` | `TestBouncerEntry_ApproveSeam` | yes | yes |
| `TestBouncerEntry_ReportNamePinning` | `TestBouncerEntry_ApproveSeam` | yes | yes |
| `TestBouncerEntry_ReportNameKeyRejected` | `TestBouncerEntry_ApproveSeam` | yes | yes |
| `TestBouncerEntry_ParentNamePassesToJudgePrompt` | `TestBouncerEntry_ApproveSeam` | yes | no |
| `TestBouncerEntry_CirclingReasonSlugAndBudget` | `TestHardenRoundKey` | yes | no |
| `TestBurlerHalfEntries_RelativePathException` | `TestBurlerHalfEntries_RunDirectory` | yes | yes |
| `TestBurlerHalfEntries_StrictUnknownKeys` | `TestEveryEntry_Construction`, `TestBurlerHalfEntries_ColorSegment`, `TestBurlerReviewEntry_ProfileMapping`, `TestBurlerReviewEntry_ClusterFan` | yes | yes |
| `TestBurlerFixEntry_RoutesDecisionFindingsThroughEnvNotifyParent` | `TestBurlerHalfEntries_ColorSegment` | yes | no |
| `TestDarnWriteEntry_ConstructionFailures` | `TestDarnWriteEntry_HappyPath`, `TestEveryEntry_Construction` | yes | yes |
| `TestDescribeEntry_ConstructionFailures` | `TestEveryEntry_Construction` | yes | yes |
| `TestDiscussionWriteEntry_ConstructionFailures` | `TestEveryEntry_Construction` | yes | yes |
| `TestDiscussionWriteEntry_HappyPath` | `TestEveryEntry_Construction`, `TestDiscussionWriteEntry_CallDone`, `TestPartsPlanWriteEntry` | yes | yes |
| `TestDiscussionWriteEntry_CallDone` | `TestDiscussionWriteEntry_GateConfig`, `TestEveryEntry_Construction`, `TestDiscussionWriteEntry_HappyPath` | no | yes |
| `TestImplementerEntry_WebsterBuildsTheWebsterProducer` | `TestEveryEntry_Construction` | yes | yes |
| `TestMultiLLMEntry_ComposedTable` | `TestEveryEntry_Construction`, `TestBurlerFixEntry_GateConfig`, `TestResolveGateSpec` | yes | yes |
| `TestPlanWriteEntry_ConstructionFailures` | `TestEveryEntry_Construction` | yes | yes |
| `TestPlanWriteEntry_HappyPath` | `TestEveryEntry_Construction`, `TestPlanWriteEntry_CallDone`, `TestPartsPlanWriteEntry` | yes | yes |
| `TestPlanWriteEntry_CallDone` | `TestPlanWriteEntry_GateConfig`, `TestEveryEntry_Construction`, `TestDiscussionWriteEntry_CallDone`, `TestPlanWriteEntry_CallAppendsPriorPlanBlock` | no | yes |
| `TestPlanWriteEntry_CallAppendsPriorPlanBlock` | `TestEveryEntry_Construction`, `TestPlanWriteEntry_CallDone` | yes | no |
| `TestPRReviewEntry` | `TestEveryEntry_Construction` | yes | yes |
| `TestRaddleEntries` | `TestEveryEntry_Construction` | yes | yes |
| `TestRecordSeedEntry` | `TestEveryEntry_Construction` | yes | yes |
| `TestRecordWriteEntry` | `TestEveryEntry_Construction` | yes | yes |
| `TestSamplerSessionEntry` | `TestEveryEntry_Construction` | yes | yes |
| `TestSimpleEntries_UnderfilledEnv` | `TestEveryEntry_Construction` | yes | yes |
| `TestWebsterEntry_SeamFields` | `TestEveryEntry_Construction` | yes | yes |
| `TestRegistry_DescribeAndDescriptionGate` | `TestEveryEntry_Construction`, `TestResolveGateSpec` | yes | yes |
| `TestToldGeometryInvariant_AllowlistOnly` | `TestAheadCheckEntry` | yes | no |
| `TestMultiLLMFixtureRecipe_BuildsAndRunsAgainstFakeSeats` | `TestEveryEntry_Construction`, `TestBurlerFixEntry_GateConfig`, `TestConfigStringSlice` | yes | no |

Run after the cut, stderr: `redundancy: internal/shedrecipe (78 tests)`.

| Test | Covering tests | Removable | Contained module-wide |
|---|---|---|---|
| `TestBouncerEntry_HappyPath` | `TestBouncerEntry_ApproveSeam` | yes | no |
| `TestBouncerEntry_ParentNamePassesToJudgePrompt` | `TestBouncerEntry_ApproveSeam` | yes | no |
| `TestBouncerEntry_CirclingReasonSlugAndBudget` | `TestHardenRoundKey` | yes | no |
| `TestBurlerFixEntry_RoutesDecisionFindingsThroughEnvNotifyParent` | `TestBurlerHalfEntries_ColorSegment` | yes | no |
| `TestDiscussionWriteEntry_GateConfig` | `TestPlanWriteEntry_GateConfig`, `TestDiscussionWriteEntry_CallDone` | yes | yes |
| `TestMultiLLMEntry_ComposedTable` | `TestEveryEntry_Construction`, `TestResolveGateSpec` | yes | yes |
| `TestPlanWriteEntry_CallDone` | `TestPlanWriteEntry_GateConfig`, `TestEveryEntry_Construction`, `TestDiscussionWriteEntry_CallDone`, `TestPlanWriteEntry_CallAppendsPriorPlanBlock` | no | yes |
| `TestPlanWriteEntry_CallAppendsPriorPlanBlock` | `TestPlanWriteEntry_CallDone` | yes | no |
| `TestWebsterEntry_GateKeys` | `TestEveryEntry_Construction`, `TestResolveGateSpec` | yes | no |
| `TestToldGeometryInvariant_AllowlistOnly` | `TestAheadCheckEntry` | yes | no |
| `TestMultiLLMFixtureRecipe_BuildsAndRunsAgainstFakeSeats` | `TestEveryEntry_Construction`, `TestBurlerFixEntry_GateConfig`, `TestConfigStringSlice` | yes | no |

The candidates left are kept: each asserts an Env value, seam or Config key reaching its producer that no other test asserts, or the card names it.

After the cut: 8107 test lines, 78 top-level tests, `tier1` 16 git calls and 16 processes.

Deleted:

- `TestSimpleEntries_UnderfilledEnv`: the construction table's refusals; the unread-field cases are past its rule's branch rows.
- `TestWebsterEntry_SeamFields`: the `Implementer` rows of the construction table.
- `TestFinalizeEntry_LandingRejected`: a lower package's own answer.
- `TestLifecycleEntries_HappyPath`, `TestLifecycleEntries_RejectsEmptySlug`, `TestLifecycleEntries_RejectsBadScratchDir`, `TestLifecycleEntries_RejectsNilSeams`: the construction table's lifecycle rows.
- `TestInnerRunEntry_NilNowIsAccepted`: the construction table's `InnerRun` row.
- `TestInnerRunEntry_PollConfigKeys`, `TestInnerRunEntry_NoticeQuietKey`, `TestInnerRunEntry_DriverExitGraceKey`, `TestInnerRunEntry_NoticeProbeKey`: folded into `TestInnerRunEntry_ConfigKeys`.
- `TestPlanWriteEntry_ConstructionFailures`, `TestDiscussionWriteEntry_ConstructionFailures`, `TestDarnWriteEntry_ConstructionFailures`, `TestDescribeEntry_ConstructionFailures`: the construction table's rows.
- `TestPlanWriteEntry_HappyPath`, `TestDiscussionWriteEntry_HappyPath`: the construction table; the findings-file case moved into each entry's `CallDone` test.
- `TestPRReviewEntry`, `TestRaddleEntries`, `TestRecordSeedEntry`, `TestRecordWriteEntry`, `TestSamplerSessionEntry`: the construction table's rows.
- `TestImplementerEntry_WebsterBuildsTheWebsterProducer`: `TestImplementerEntry_GuardsElement` asserts the webster producer's type.
- `TestRegistry_DescribeAndDescriptionGate`: `TestResolveGateSpec` and the construction table.
- `TestBurlerHalfEntries_StrictUnknownKeys`: the construction table's `BurlerReview` and `BurlerFix` rows.
- `TestBurlerHalfEntries_RelativePathException`: `TestBurlerReviewEntry_ProfileMapping`; the absolute value is past its rule's branch rows.
- `TestBouncerEntry_ArtifactPathsResolveUnderAnchorPath`: `TestBouncerEntry_Subject` asserts the path under the anchor.
- `TestBouncerEntry_ReportNamePinning`: `TestBouncerEntry_ApproveSeam` reaches the judge over `round-1-review.md`.
- `TestBouncerEntry_ReportNameKeyRejected`: a past finding with no kept break.
- `TestResolveGateSpec_AbsentKeyIsUngated`, `TestResolveGateSpec_CleanRequiresAbsoluteWorktreeRoot`, `TestResolveGateSpec_ListOrderAndPassOnCap`, `TestResolveGateSpec_OtherNamesCarryNoFinal`, `TestResolveGateSpec_PlanGatesRequirePlanIndex`: rows of `TestResolveGateSpec`.
- `TestResolveGateSpec_RedFirstEntryMayHoldAndCarriesAFinal`, `TestResolveGateSpec_RedFirstRendersTheCallOfTheRowsOwnGateKey`, `TestResolveGateSpec_RedFirstRequiresItsEnv`, `TestResolveGateSpec_Rejections`: rows of `TestResolveGateSpec`.
- `TestResolveGateSpec_UnknownNameListsTheLegalValues`, `TestResolveGateSpec_ValidOneEntryPerVocabularyName`, `TestResolveGateSpec_VerifyRequiresAbsoluteEnvRoots`, `TestResolveGateSpec_ZeroAttemptsEntryStillResolves`: rows of `TestResolveGateSpec`.
- `TestEveryEntry_RejectsUnknownConfigKey`: the unknown-key rows of `TestEveryEntry_Construction`.
- `TestGateCapableEntries_RejectLeftoverOldKeys`: the leftover-key rows of `TestResolveGateSpec`.

### internal/shedengine

Run before the cut, stderr: `redundancy: internal/shedengine (172 tests)`.
Its candidate list, all removable and contained module-wide unless marked:
`TestComposeActivity`, `TestStep_RoutedStuckReadsAsBounce`, `TestStep_SelfBounceReadsBouncedToItself`, `TestStep_HaltsReadStuckAndResumeKeepsIt`,
`TestRun_AwaitingHaltsWithReason`, `TestStep_AwaitingThenStepRecallsSameProducer`, `TestRun_AwaitingDoesNotSpendBounceBudget`,
`TestStep_AwaitingStatusPassesReadGate`, `TestStep_AwaitingPersistsAndReturnsParentNotice`, `TestStep_AwaitingWithoutNoticeOmitsField`,
`TestStep_NonAwaitingOutcomesLeaveNoticeAbsent`, `TestStep_GenerationStartSkipsBudgetComparison`, `TestStep_StuckCauseOnItsEntry`,
`TestStep_ExemptStuckRoutesAndPersistsFlag`, `TestStep_ExemptStuckInterleavedWithinBudget`, `TestStep_ExemptStuckAfterBudgetFullySpent`,
`TestStep_ExemptStuckWithoutOnStuckStillBlocks`, `TestStep_NonStuckOutcomeIgnoresBudgetExempt`, `TestStep_GateAttempts`,
`TestGoto_StepResumesAtTarget`, `TestStep_UnknownCurrentProducerNamesGoto`, `TestStep_BudgetHaltResumeGrantsOneBudget`,
`TestGoto_BlockedRunAdmitsOnlyEarlierRows`, `TestEpisodeStuckCount_Boundaries` (not removable), `TestAppendOrFold_Folds`,
`TestStatusWritesOutsideAStep_ClearTheRefusalKind`, `TestStep_PersistsTheHaltKindUntilTheNextWrite`,
`TestStep_PersistsTheRefusalKindUntilTheNextWrite`, `TestStep_RerouteMovesToTargetAndEndsTargetSegmentEpisode`,
`TestRun_DoneOfRowResetsRerouteCount`, `TestResumeMarks`, `TestResumeWriteDue`, `TestRun_CommitStatusCalledOnEveryWritePath`,
`TestRun_CommitStatusNilIsSilentNoOp`, `TestRun_CommitStatusErrorHaltsRunWithWriteAlreadyDurable`,
`TestRun_CommitStatusReceivesTransitionProducerAndState`, `TestStep_StartWriteNamesTheFirstRow`, `TestStep_StartWriteWithAnEntryGatedFirstRow`,
`TestRun_CommitStatusRunsOutsideTheStateWriteLock`, `TestRun_PauseRequestedMidList`, `TestRun_ResumeAfterPause`,
`TestRun_CancelledBetweenProducers` (not removable), `TestRun_CancelledDuringProducerCall`, `TestRun_CrashRecovery`, `TestRun_ResumeAfterHalt`,
`TestRun_ResumeWritesRunningBeforeCallingTheProducer`, `TestRun_AlreadyRunningStateWritesNothingExtra`, `TestRun_RerunIdempotence`,
`TestRun_RerunResultEquality`, `TestRun_RerunWithChangedProducerList`, `TestRun_ExternalWriteSurvivesPersist` (not contained),
`TestRun_ProductPassthrough`, `TestRun_PersistFailure` (not contained), `TestRun_MissingStatusFile` (not removable),
`TestRun_CurrentProducerNotFound`, `TestRun_UnknownTopLevelKeyBeforeRead`, `TestRun_LockAlreadyHeld`, `TestRun_LockParentCreation`,
`TestRun_HappyPath`, `TestRun_CompletionTerminalValues`, `TestRun_UnconditionalRecall`, `TestRun_StuckWithOnStuckTarget`,
`TestRun_StuckWithNoTarget`, `TestRun_BounceBudgetExhaustion`, `TestRun_MaxBouncesZeroResolvesToDefault`, `TestRun_ProducerError`,
`TestStep_EmptyCurrentProducerStartsAtTheFirstRow`, `TestStep_EmptyCurrentProducerPausesBeforeTheFirstRow` (not removable),
`TestStep_EmptyCurrentProducerOnAGatedFirstRowKeepsTheRowWhenItHalts`, `TestRowAt`, `TestStep_NoOutcomeErrorKeepsEmptyHistoryAnArray`,
`TestRun_UnrecognisedOutcome`, `TestRun_EmptyOnDoneFinishesFromNonLastPosition`, `TestRun_OnDoneSkipsForward`, `TestRun_OnDoneRoutesBackward`,
`TestRun_EpisodeBudgetIndependenceAcrossProducers`, `TestRun_MaxBouncesInheritance`,
`TestRun_BudgetDerivedFromPreExistingHistoryAcrossInvocations`, `TestRun_EpisodeResetsOnProducersOwnDone`,
`TestRun_EpisodeIgnoresOtherProducersDoneEntry`, `TestRun_NeverPassingGateAccumulatesAllTime`, `TestRun_FailurePathDoneEntryTerminatesEpisode`,
`TestRun_StuckAttributionIgnoresOtherProducersEntries`, `TestRun_BlockPathArithmetic`,
`TestRun_BudgetHaltNamesTheStuckThatRoutedThere` (not removable), `TestRun_StuckReasonReachesResult`, `TestRunFlow`,
`TestStatus_JSONRoundTrip`, `TestState_Valid`, `TestStepRunEquivalence`, `TestStep_ExemptStuckFoldsIntoOneEntry`,
`TestStep_FoldRecomposesActivityLast`, `TestStep_FoldingStepCommitsOnce`, `TestStep_NoVerdictWriteCarriesActivityLastAfterFold`,
`TestStep_CountedAndExemptStucksDoNotFold`, `TestStep_RepeatedBlockingHaltFolds`, `TestStep_AwaitingEndsAFold`,
`TestStep_DoneWithNonEmptyOnDone`, `TestStep_DoneWithEmptyOnDone`, `TestStep_StuckWithinBudget`, `TestStep_StuckWithNoOnStuck` (not removable),
`TestStep_StuckAtBudgetBoundary`, `TestStep_PauseRequested`, `TestStep_CancelledContextWithProducerError` (not removable),
`TestStep_ProducerHardErrorHealthyContext`, `TestStep_UnrecognisedOutcome` (not removable), `TestStep_AlreadyDone`,
`TestStep_ResumeFromHaltedStates`, `TestStep_EmptyOutcomeWithError`, `TestStep_MissingStatusFileNamesSeeding`,
`TestStep_LockReleasedBetweenCalls`, `TestStep_PreamblePreparesLockDirs`, `TestStep_ValidateFailsBeforeTouchingLock`,
`TestStep_StuckReasonPersistence`, `TestStep_BouncingStuckKeepsItsReasonOutOfTheError`, `TestStep_BudgetArmIgnoresProducerReason`,
`TestStep_ToldMissingStatusWayForward`, `TestStep_PauseBeforeCondition`, `TestStep_PauseAfterCondition`, `TestStep_StampsTheToldMachine`,
`TestDecideOutcome`, `TestMarkTransient` (not removable), `TestStep_TransientClassification`, `TestStep_ResumeClearsTransient` (not removable),
`TestStep_VerdictsNeverClassify`.

Run after the cut, stderr: `redundancy: internal/shedengine (81 tests)`.
Its candidate list, all removable and contained module-wide unless marked:
`TestComposeActivity`, `TestStep_AwaitingPersistsAndReturnsParentNotice`, `TestStep_GenerationStartSkipsBudgetComparison`,
`TestStep_StuckCauseOnItsEntry`, `TestStep_GateAttempts` (not removable), `TestStep_UnknownCurrentProducerNamesGoto`,
`TestStep_BudgetHaltResumeGrantsOneBudget` (not removable), `TestAppendOrFold_Folds`, `TestStatusWritesOutsideAStep_ClearTheRefusalKind`,
`TestStep_PersistsTheHaltKindUntilTheNextWrite`, `TestStep_PersistsTheRefusalKindUntilTheNextWrite`, `TestRun_DoneOfRowResetsRerouteCount`,
`TestResumeMarks`, `TestResumeWriteDue`, `TestRun_CommitStatusErrorHaltsRunWithWriteAlreadyDurable`,
`TestStep_StartWriteWithAnEntryGatedFirstRow`, `TestRun_CommitStatusRunsOutsideTheStateWriteLock`,
`TestRun_ExternalWriteSurvivesPersist` (not contained), `TestRun_MissingStatusFile`,
`TestStep_EmptyCurrentProducerPausesBeforeTheFirstRow` (not removable), `TestStep_NoOutcomeErrorKeepsEmptyHistoryAnArray`, `TestRunFlow`,
`TestStep_ExemptStuckFoldsIntoOneEntry`, `TestStep_AlreadyDone`, `TestStep_ResumeFromHaltedStates`, `TestStep_StuckReasonPersistence`,
`TestStep_ToldMissingStatusWayForward` (not removable), `TestStep_PauseBeforeCondition`, `TestStep_PauseAfterCondition`,
`TestStep_StampsTheToldMachine`, `TestDecideOutcome`, `TestMarkTransient` (not removable), `TestStep_TransientClassification`,
`TestStep_ResumeClearsTransient` (not removable).

The candidates left are kept: the card names them, or each asserts a status record field, a rule row or a way forward that no other kept test asserts.
No test name of this package is relied on by `internal/battenshed`.

After the cut: 5963 test lines, 81 top-level tests, `tier1` 1853 git calls and 1853 processes.

Deleted:

- `TestStep_RoutedStuckReadsAsBounce`, `TestStep_SelfBounceReadsBouncedToItself`: the bounce row of `TestComposeActivity`.
- `TestStep_HaltsReadStuckAndResumeKeepsIt`: the halted-state row of `TestComposeActivity`.
- `TestRun_AwaitingHaltsWithReason`: the awaiting row of `TestDecideOutcome` and the entered-row case of `TestStep_EntryGate`.
- `TestStep_AwaitingThenStepRecallsSameProducer`: the entered-row case of `TestStep_EntryGate`.
- `TestRun_AwaitingDoesNotSpendBounceBudget`: the awaiting row added to `TestEpisodeStuckCount_Boundaries`.
- `TestStep_AwaitingStatusPassesReadGate`: the `StateAwaiting` row of `TestStep_ResumeFromHaltedStates`.
- `TestOriginParentRunStatus_ReadsTheTakeover`, `TestUpstreamRunUnfinished`: subtests of `TestRejectedRecordsPush_ReadsTheTakeover`.
- `TestStep_AwaitingWithoutNoticeOmitsField`, `TestStep_NonAwaitingOutcomesLeaveNoticeAbsent`: `TestStep_AwaitingPersistsAndReturnsParentNotice`.
- `TestStep_ExemptStuckRoutesAndPersistsFlag`: `TestStep_ExemptStuckFoldsIntoOneEntry`.
- `TestStep_ExemptStuckInterleavedWithinBudget`, `TestStep_ExemptStuckAfterBudgetFullySpent`: the exempt row of `TestDecideOutcome` and `TestEpisodeStuckCount_FoldedEqualsUnfolded`.
- `TestStep_ExemptStuckWithoutOnStuckStillBlocks`: the no-route rows of `TestDecideOutcome`.
- `TestStep_NonStuckOutcomeIgnoresBudgetExempt`, `TestStep_VerdictsNeverClassify`: a case past its rule's branch rows.
- `TestHistoryEntry_MissingBudgetExemptDecodesAndCounts`, `TestHistoryEntry_FoldFieldsOmittedWhenZero`, `TestStatus_JSONRoundTrip`: a lower package's own answer, the JSON codec.
- `TestGoto_StepResumesAtTarget`: the goto move of `TestRunFlow` and the entered row of `TestGoto_MovesBlockedRunToTarget`.
- `TestGoto_BlockedRunAdmitsOnlyEarlierRows`: the rows of `TestGotoAdmitted`.
- `TestStep_RerouteMovesToTargetAndEndsTargetSegmentEpisode`: `TestRunFlow` and the reroute rows of `TestEpisodeStuckCount_Boundaries`.
- `TestRun_CommitStatusCalledOnEveryWritePath`, `TestRun_CommitStatusReceivesTransitionProducerAndState`, `TestStep_StartWriteNamesTheFirstRow`: `TestStep_StartWriteWithAnEntryGatedFirstRow`.
- `TestRun_CommitStatusNilIsSilentNoOp`: `TestRunFlow`.
- `TestRun_PauseRequestedMidList`: `TestRun_ExternalWriteSurvivesPersist`.
- `TestRun_ResumeAfterPause`: the paused moves of `TestRunFlow`.
- `TestRun_CancelledBetweenProducers`: the cancelled case of `TestStep_PauseRequested`.
- `TestRun_CancelledDuringProducerCall`: `TestStep_CancelledContextWithProducerError`.
- `TestRun_CrashRecovery`: `TestStep_ResumeClearsTransient`.
- `TestRun_ResumeAfterHalt`: `TestStep_ResumeFromHaltedStates`.
- `TestRun_ResumeWritesRunningBeforeCallingTheProducer`: the halted rows of `TestStep_ResumeFromHaltedStates`, which read the status during the producer call.
- `TestRun_AlreadyRunningStateWritesNothingExtra`: the running row of `TestResumeWriteDue` holds the decision.
- `TestRun_RerunIdempotence`, `TestRun_RerunResultEquality`, `TestRun_RerunWithChangedProducerList`: `TestStep_AlreadyDone`, whose status now names a row the list no longer holds.
- `TestRun_ProductPassthrough`: `TestRun_ExternalWriteSurvivesPersist`.
- `TestRun_PersistFailure`: `TestRun_StatusFileDeletedMidRun`.
- `TestRun_CurrentProducerNotFound`: `TestStep_UnknownCurrentProducerNamesGoto`.
- `TestRun_MalformedStatusFile`, `TestRun_UnknownTopLevelKeyBeforeRead`: a lower package's own answer, `internal/state`'s codec.
- `TestRun_LockAlreadyHeld`, `TestStep_LockReleasedBetweenCalls`: `TestStep_ErrShedBusy`.
- `TestRun_LockParentCreation`, `TestStep_PreamblePreparesLockDirs`: `TestLockedCheck_RefusesUnderTheRunLock`.
- `TestRun_SameLockPathIsValidationError`, `TestStep_ValidateFailsBeforeTouchingLock`: the rows of `TestShed_Validate`.
- `TestState_Valid`: `TestRun_UnrecognisedState`, and the `StateCancelled` row of `TestStep_ResumeFromHaltedStates`.
- `TestStepRunEquivalence`, `TestRun_HappyPath`, `TestRun_CompletionTerminalValues`, `TestStep_DoneWithNonEmptyOnDone`, `TestStep_DoneWithEmptyOnDone`: `TestRunFlow`.
- `TestRun_EmptyOnDoneFinishesFromNonLastPosition`, `TestRun_OnDoneSkipsForward`, `TestRun_OnDoneRoutesBackward`: the chains of `TestRunFlow`.
- `TestRun_UnconditionalRecall`: a past finding with no kept break.
- `TestRun_StuckWithOnStuckTarget`, `TestStep_StuckWithinBudget`: `TestRunFlow` and `TestRun_BudgetHaltNamesTheStuckThatRoutedThere`.
- `TestRun_StuckWithNoTarget`: the no-route rows of `TestDecideOutcome`, one added over a spent budget.
- `TestStep_StuckWithNoOnStuck`, `TestRun_StuckReasonReachesResult`: `TestStep_StuckReasonPersistence`.
- `TestRun_BounceBudgetExhaustion`, `TestStep_StuckAtBudgetBoundary`: the budget rows of `TestDecideOutcome` and `TestStep_BudgetHaltResumeGrantsOneBudget`.
- `TestRun_MaxBouncesZeroResolvesToDefault`, `TestRun_MaxBouncesInheritance`: `TestBounces_CountAndBudgetInheritance`.
- `TestRun_EpisodeBudgetIndependenceAcrossProducers`, `TestRun_EpisodeIgnoresOtherProducersDoneEntry`, `TestRun_StuckAttributionIgnoresOtherProducersEntries`: the other-row rows of `TestEpisodeStuckCount_Boundaries`.
- `TestRun_EpisodeResetsOnProducersOwnDone`, `TestRun_FailurePathDoneEntryTerminatesEpisode`: the own-done row added to `TestEpisodeStuckCount_Boundaries`.
- `TestRun_BudgetDerivedFromPreExistingHistoryAcrossInvocations`, `TestRun_NeverPassingGateAccumulatesAllTime`, `TestRun_BlockPathArithmetic`: the capped and unbroken-episode rows of `TestEpisodeStuckCount_Boundaries` and `TestStep_BudgetHaltResumeGrantsOneBudget`.
- `TestRun_ProducerError`: `TestStep_TransientClassification`, which now asserts the persisted error, and `TestStep_NoOutcomeErrorKeepsEmptyHistoryAnArray`.
- `TestStep_ProducerHardErrorHealthyContext`: `TestStep_TransientClassification`.
- `TestStep_EmptyOutcomeWithError`: `TestStep_NoOutcomeErrorKeepsEmptyHistoryAnArray`.
- `TestStep_UnrecognisedOutcome`: `TestRun_UnrecognisedOutcome`.
- `TestStep_EmptyCurrentProducerStartsAtTheFirstRow`, `TestStep_EmptyCurrentProducerOnAGatedFirstRowKeepsTheRowWhenItHalts`: `TestStep_StartWriteWithAnEntryGatedFirstRow`.
- `TestRowAt`: the empty-producer row of `TestProgressAt`.
- `TestStep_MissingStatusFileNamesSeeding`: `TestGoto_MissingStatusFileWayForward` and `TestStep_ToldMissingStatusWayForward`.
- `TestStep_BouncingStuckKeepsItsReasonOutOfTheError`: `TestRun_BudgetHaltNamesTheStuckThatRoutedThere`.
- `TestStep_BudgetArmIgnoresProducerReason`: `TestStep_BudgetHaltResumeGrantsOneBudget`.
- `TestAppendOrFold_FoldThenDoneThenStuckAppendsFresh`, `TestStep_CountedAndExemptStucksDoNotFold`, `TestStep_AwaitingEndsAFold`: the rows of `TestAppendOrFold_Appends`.
- `TestStep_FoldRecomposesActivityLast`, `TestStep_FoldingStepCommitsOnce`, `TestStep_NoVerdictWriteCarriesActivityLastAfterFold`: `TestStep_ExemptStuckFoldsIntoOneEntry`.
- `TestStep_RepeatedBlockingHaltFolds`: the one-cause row of `TestStep_StuckCauseOnItsEntry`.

### internal/shedverbs

Run before the cut, stderr: `redundancy: internal/shedverbs (100 tests)`.
Its candidate list, all removable and contained module-wide unless marked:
`TestGotoCmd_PassesToldWayForwardTexts` (not contained), `TestGotoCmd_PassingPreGotoMoves`, `TestStatusCmd_NonTerminalPrintsEnvelope`,
`TestStatusCmd_JSONFlagPrintsEnvelopeOnTerminal`, `TestStatusCmd_AbsentFileOnTerminalStillReportsEnvelope` (not removable),
`TestLoop_TransientRestepOnce`, `TestLoop_ClassLeftToTheDriverIsNotRestepped` (not removable, not contained),
`TestLoop_ChildStdoutIsMarkedInTheLoopLog`, `TestStderrExcerpt`, `TestDecideExitEvidence`, `TestPauseCmd_SetsPauseRequested` (not removable),
`TestRunCmd_SuccessEnvelope`, `TestRunCmd_ProducerHardError`, `TestRunCmd_PostRunRunsOnErrorPathBeforeEnvelope`,
`TestStatusCmd_LastStepCarriesBuildIdentity`, `TestStatusCmd_AbsentFile_Refuse` (not removable), `TestStatusCmd_AbsentFile_FoundFalse`,
`TestStatusCmd_OwnJSONFlagRunsUnderGlobalJSONHelp` (not contained), `TestStatusCmd_StatusExtrasErrorVerbatim` (not removable),
`TestStatusCmd_DecodeErrorPrefixIsTold` (not removable), `TestStatusCmd_AbsentLockDirReadsWithoutCreatingIt` (not contained),
`TestStatusCmd_WatchAgainstAbsentFile_ReturnsDispositionImmediately`, `TestStatusCmd_FoundEnvelope_IdleGaps`,
`TestStatusCmd_FoundEnvelope_RunIDAndProgress`, `TestStatusCmd_ErrorEnvelopesCarryTraceDirOnly`,
`TestStatusCmd_TraceDirMatchesOverride` (not contained), `TestRenderStatusLine_ProducerReasonReachesWait` (not removable, not contained),
`TestStepCmd_PreStepErrorReachesKindAndSkipsBuildShed`, `TestStepCmd_BusyTreatment` (not contained),
`TestStepCmd_ProducerHardErrorReachesKindProducer`, `TestStepCmd_PostStepOrderingAndScope` (not removable), `TestStepCmd_AfterStep`,
`TestStepCmd_ErrorEnvelopesCarryTransientClassAndRefusalKind` (not contained), `TestStepCmd_SuccessEnvelopeEchoesLocations`,
`TestStepCmd_SuccessEnvelopeCarriesIdentityAndProgress` (not removable, not contained), `TestVerbsFlow` (not contained),
`TestStepRefusal` (not removable), `TestDecideChildStop`, `TestStepCmd_TraceFileHoldsBoundaryRecords` (not contained),
`TestStepCmd_InflightRecordExistsWhileProducerRuns`, `TestStepCmd_NoStepsDirKeepsNoRecords`, `TestStepRecords_NothingUnderStatusTree`.

Run after the cut, stderr: `redundancy: internal/shedverbs (71 tests)`.
Its candidate list, all removable and contained module-wide unless marked:
`TestGotoCmd_PassesToldGuard` (not contained), `TestLoop_ArbiterAttemptConsumedByTheWaiter` (not contained),
`TestLoop_ChildStdoutIsMarkedInTheLoopLog`, `TestPauseCmd_SetsPauseRequested`, `TestRunCmd_PostRunRunsOnErrorPathBeforeEnvelope` (not contained),
`TestStepCmd_ErrorEnvelopesCarryTransientClassAndRefusalKind` (not contained), `TestStepCmd_ResumeRecordsCaller` (not contained),
`TestDecideChildStop`, `TestStepCmd_InflightRecordExistsWhileProducerRuns`.

The candidates left are kept: the card names them, or each asserts a guard, a status or step record field or a log prefix that no other kept test asserts.

After the cut: 6535 test lines, 71 top-level tests, `tier1` 110 git calls and 123 processes.

Deleted:

- `TestStepCmd_PreStepErrorReachesKindAndSkipsBuildShed`: the `PreStepError` row of `TestStepCmd_ErrorEnvelopesCarryLocations`.
- `TestStepCmd_BusyTreatment`: the held-run-lock row of `TestVerbsFlow` and `TestStepRefusal`.
- `TestStepCmd_ProducerHardErrorReachesKindProducer`, `TestRunCmd_ProducerHardError`: the producer-error rows of `TestStepCmd_ErrorEnvelopesCarryLocations` and `TestRunCmd_PostRunRunsOnErrorPathBeforeEnvelope`.
- `TestStepCmd_PostStepOrderingAndScope`: the success subtest of `TestStepCmd_AfterStep` holds the order; the never-called cases are past its rule's branch rows.
- `TestStepCmd_SuccessEnvelopeEchoesLocations`: the full key set of `TestStepCmd_ShortEnvelopeOnStdoutFullEnvelopeInRecord`.
- `TestStepCmd_SuccessEnvelopeCarriesIdentityAndProgress`: its caller rows are `TestStepCmd_ResumeRecordsCaller`; progress is in `TestVerbsFlow`.
- `TestStepCmd_TraceFileHoldsBoundaryRecords`: a wording pin of the log messages.
- `TestStepCmd_NoStepsDirKeepsNoRecords`, `TestStepRecords_NothingUnderStatusTree`: `TestStepCmd_RecordWriteFailureLeavesEnvelopeUnchanged`; the rest is past its rule's branch rows.
- `TestRunCmd_SuccessEnvelope`: the run row of `TestVerbsFlow`.
- `TestGotoCmd_PassingPreGotoMoves`: `TestGotoCmd_MovesBlockedRunOntoRow`; a passing hook is past its rule's branch rows.
- `TestGotoCmd_PassesToldWayForwardTexts`: renamed `TestGotoCmd_PassesToldGuard`; the told way-forward texts are wording pins.
- `TestStatusCmd_NonTerminalPrintsEnvelope`, `TestStatusCmd_JSONFlagPrintsEnvelopeOnTerminal`: the found envelope of `TestStatusCmd_FoundEnvelope_GenericCore`.
- `TestStatusCmd_AbsentFile_FoundFalse`, `TestStatusCmd_OwnJSONFlagRunsUnderGlobalJSONHelp`, `TestStatusCmd_AbsentLockDirReadsWithoutCreatingIt`: `TestStatusCmd_AbsentFileOnTerminalStillReportsEnvelope`; a past finding with no kept break.
- `TestStatusCmd_WatchAgainstAbsentFile_ReturnsDispositionImmediately`: `TestStatusCmd_AbsentFile_Refuse`.
- `TestStatusCmd_LastStepCarriesBuildIdentity`: `TestLastStepOf_BuildIdentity`.
- `TestStatusCmd_FoundEnvelope_IdleGaps`: `TestIdleGapsOf` and `TestStatusCmd_FoundEnvelope_GenericCore`.
- `TestStatusCmd_FoundEnvelope_RunIDAndProgress`: the status rows of `TestVerbsFlow`.
- `TestStatusCmd_ErrorEnvelopesCarryTraceDirOnly`, `TestStatusCmd_TraceDirMatchesOverride`, `TestStatusCmd_WaitingErrorVerbatim`: cases past their rule's branch rows.
- `TestUnavailableLine_DedupesAcrossPolls`: the unavailable row of `TestPrintStatusLinesOnChange_LineSequences`.
- `TestEnsureStatusLockDir_ErrorReusesToldPrefix`, `TestRenderStatusLine_ProducerReasonReachesWait`: wording pins.
- `TestLoop_TransientRestepOnce`: the re-step row of `TestLoop_RunsUntilStopAndPrintsOneEnvelope`, `TestLoop_ClassLeftToTheDriverIsNotRestepped` and `TestDecideChildStop`.
- `TestStderrExcerpt`: the step stderr clause of `TestUntilStop_DeadLoopStopsLoopExited`.
- `TestLoopReadFailuresLogOncePerEpisode`: a past finding about log levels with no kept break.
- `TestLoopIntegration_ASignalledChildStaysRecordedInFlight`, `TestLoopIntegration_ChildTreeDiesWithLoop`, `TestLoopIntegration_KeeperWaitsThroughATerminatingSignal`, `TestLoopIntegration_PanicKillsTheInFlightStepTree`, `TestLoopIntegration_ProcessExitsAreMarked`: the rows of `TestLoopIntegration_ProcessTree`.

### internal/loomshed

Run before the cut, stderr: `redundancy: internal/loomshed (101 tests)`.
Candidates, each with its covering tests, removable and contained module-wide:

| Test | Covering tests | Removable | Contained module-wide |
|---|---|---|---|
| `TestUpdatePlanAhead_KeepsAnUnknownKey` | `TestAheadCheck_Call` | yes | yes |
| `TestValidatePlan_AheadSnapshots` | `TestValidatePlan_AheadSnapshotRead`, `TestValidatePart_AheadSnapshots` | yes | yes |
| `TestValidatePlan_AheadSkipDropsScope` | `TestValidatePlan_AheadSnapshotRead`, `TestValidatePart_AheadSnapshots` | yes | yes |
| `TestValidatePlan_AheadMemberGlyph` | `TestNewPlanGate`, `TestValidatePart_AheadSnapshots` | yes | no |
| `TestValidatePart_AheadSnapshots` | `TestJoinParts`, `TestValidatePlan_AheadMemberGlyph`, `TestPlanGateFindings` | no | no |
| `TestCancellation_RealProducersReturnErrorNotStuck` | `TestWebsterProducer_Call` | yes | yes |
| `TestEntryErr` | `TestRecordWrite_Call` | yes | yes |
| `TestCancelErr` | `TestRecordSeed_Call` | yes | yes |
| `TestDependencyAwait_Call_ParksOnAPendingDependency` | `TestDependencyAwait_Flow` | no | yes |
| `TestDependencyAwait_Call_MergesOnceNothingIsPending` | `TestDependencyAwait_Flow`, `TestDependencyAwait_Call_ReAligns`, `TestDependencyAwait_Call_ResumesAfterTheMerge` | no | yes |
| `TestDependencyAwait_Call_ResumesAfterTheMerge` | `TestDependencyAwait_Call_MergesOnceNothingIsPending` | yes | yes |
| `TestDependencyAwait_Flow` | `TestDependencyAwait_Call_Stucks`, `TestDependencyAwait_Call_MergesOnceNothingIsPending`, `TestDependencyAwait_Call_ParksOnAPendingDependency` | yes | yes |
| `TestDecideAwait` | `TestDependencyAwait_Call_ReAligns`, `TestDependencyAwait_Call_Stucks`, `TestDependencyAwait_Call_MergesOnceNothingIsPending`, `TestDependencyAwait_Call_IsDoneAtOnce`, `TestDependencyAwait_Call_MergeErrorIsTheCallsError`, `TestDependencyAwait_Call_ParksOnAPendingDependency` | yes | yes |
| `TestRealignCardCount` | `TestDependencyAwait_Call_ReAligns` | yes | yes |
| `TestDiscussionWrite_Call` | `TestDarnWrite_Call`, `TestDiscussionWrite_NilCommitSeamIsANamedError` | yes | yes |
| `TestWriteRows` | `TestDarnWrite_Call`, `TestRecordWrite_Call`, `TestRecordSeed_Call`, `TestPlanWrite_Call`, `TestDiscussionWrite_NilCommitSeamIsANamedError` | yes | yes |
| `TestDiscussionGate_FailureSurfacesItsFindings` | `TestNewDiscussionGate` | yes | yes |
| `TestPlanGate_FailureSurfacesItsFindings` | `TestNewPlanGate` | yes | no |
| `TestGateRows_StopsNameAWayForward` | `TestDarnWrite_Call`, `TestWebsterProducer_Call`, `TestWebsterProducer_CommitsTheRunRecordOnDoneOnly`, `TestPlanWrite_Call`, `TestDiscussionWrite_NilCommitSeamIsANamedError` | yes | no |
| `TestHasBlockingFinding_AgainstTheGate` | `TestJoinParts` | yes | yes |
| `TestImplementerBlocks` | `TestImplementerGuard` | yes | yes |
| `TestPlanWrite_Call` | `TestGateRows_StopsNameAWayForward`, `TestPlanWrite_PassesStuckReasonThrough` | no | yes |
| `TestLiveRound` | `TestPlanReviewSkippable` | yes | yes |
| `TestSeed_OtherFailureDoesNotMatchErrSeedExists` | `TestSeed_RefusesUndecodableFileAsExists` | yes | no |
| `TestRaddle_Flow` | `TestRaddleFile` | yes | yes |

Run after the cut, stderr: `redundancy: internal/loomshed (80 tests)`.

| Test | Covering tests | Removable | Contained module-wide |
|---|---|---|---|
| `TestUpdatePlanAhead_KeepsAnUnknownKey` | `TestAheadCheck_Call` | yes | yes |
| `TestDependencyAwait_Call_ParksOnAPendingDependency` | `TestDependencyAwait_Flow` | no | yes |
| `TestDependencyAwait_Flow` | `TestDependencyAwait_Call_Stucks`, `TestDependencyAwait_Call_MergesOnceNothingIsPending`, `TestDependencyAwait_Call_ParksOnAPendingDependency` | yes | yes |
| `TestDecideAwait` | `TestDependencyAwait_Call_ReAligns`, `TestDependencyAwait_Call_Stucks`, `TestDependencyAwait_Call_MergesOnceNothingIsPending`, `TestDependencyAwait_Call_IsDoneAtOnce`, `TestDependencyAwait_Call_MergeErrorIsTheCallsError`, `TestDependencyAwait_Call_ParksOnAPendingDependency` | yes | yes |
| `TestHasBlockingFinding_AgainstTheGate` | `TestJoinParts` | yes | yes |
| `TestImplementerBlocks` | `TestImplementerGuard` | yes | yes |
| `TestLiveRound` | `TestPlanReviewSkippable` | yes | yes |
| `TestRaddle_Flow` | `TestRaddleFile` | yes | yes |

The candidates left are kept: the card names the flows and tables,
`TestUpdatePlanAhead_KeepsAnUnknownKey` guards a record rewrite, and `TestHasBlockingFinding_AgainstTheGate` guards the gate failing closed.

After the cut: 10424 test lines, 80 top-level tests, `tier1` 713 git calls and 713 processes.

Deleted:

- `TestGateRows_StopsNameAWayForward`: way-forward wording pins; the stops and re-steps are in `TestDarnWrite_Call`, `TestWriteRows`, `TestWebsterProducer_Call` and `TestWeaverProducer_Call`.
- `TestNewPlanGate_ParsePlanSplit`: the parser's own findings; the findings and returned-error split are the absent-overview and read-fault rows of `TestNewPlanGate`.
- `TestDiscussionGate_FailureSurfacesItsFindings`, `TestPlanGate_FailureSurfacesItsFindings`: the warn-line rows of `TestNewDiscussionGate` and `TestNewPlanGate`.
- `TestBatcherRows_StuckSurfacesTheBatcherError`: the warn line is asserted in the batcher-error row of `TestWebsterProducer_Call`.
- `TestEntryErr`, `TestCancelErr`, `TestCancellation_RealProducersReturnErrorNotStuck`: the cancelled-context rows of `TestWebsterProducer_Call`, `TestWeaverProducer_Call` and `TestRecordSeed_Call`.
- `TestRealignCardCount`: the re-align cap rows of `TestDependencyAwait_Call_Stucks`.
- `TestDependencyAwait_Call_ResumesAfterTheMerge`: the merged-tip rows of `TestDecideAwait`.
- `TestValidatePlan_AheadSnapshots`, `TestValidatePlan_AheadSkipDropsScope`: the rows of `TestValidatePart_AheadSnapshots` and `TestValidatePlan_AheadSnapshotRead`.
- `TestValidatePlan_AheadMemberGlyph`: a lower package's own answer, the glyph resolver's.
- `TestDiscussionWrite_Call`, `TestPlanWrite_Call`: rows of `TestWriteRows`.
- `TestDiscussionWrite_NilCommitSeamIsANamedError`, `TestPlanWrite_NilCommitSeamIsANamedError`: the no-commit-seam rows of `TestWriteRows`.
- `TestDiscussionWrite_PassesStuckReasonThrough`, `TestPlanWrite_PassesStuckReasonThrough`: the stuck rows of `TestWriteRows`.
- `TestSeed_OtherFailureDoesNotMatchErrSeedExists`: a case past its rule's branch rows.
- `TestSamplerSession_UnsetSeam`: a case past its rule's branch rows.
- `TestRedFirstGate_FinalOnTheHeldTreeFailsFromTheHoldWithoutRunningTheCheck`, `TestRedFirstGate_HoldRunsNothingUntilACommitOrTheRecordLands`, `TestRedFirstGate_VerdictPerLabelRecordAndExitCode`: `TestRedFirstGate_GitCases`, `TestDecideRedFirstExempt` and `TestDecideRedFirstRun`.
- `TestUndoCleanGate`: the undo-gate row of `TestCleanGate`.
- `TestVerifyGate_Scenario`, `TestVerifyGate_RoundScenario`: `TestVerifyGate_Flow`.

### internal/shedadapters

Run before the cut, stderr: `redundancy: internal/shedadapters (205 tests)`.
Candidates, each with its covering tests, removable and contained module-wide:

| Test | Covering tests | Removable | Contained module-wide |
|---|---|---|---|
| `TestBouncer_Circling_AcceptWithFailedCommitResumesByClearingWithoutApprove` | `TestBouncer_Escalation_RecordedDecision`, `TestBouncer_Reentry` | yes | yes |
| `TestBouncer_Flow` | `TestBouncer_DecisionEscalation`, `TestBouncer_AutoAccept`, `TestBouncer_SoftCapRule`, `TestBouncer_Reentry` | yes | yes |
| `TestBouncer_FailingSeamIsAnError` | `TestBouncer_Reentry`, `TestBouncer_Skip_FailingApproveSkipsCommit` | yes | yes |
| `TestBouncer_Escalation_NoBudgetEscalationReturnsAPlainStuck` | `TestBouncer_AutoAccept`, `TestBouncer_SoftCapRule`, `TestBouncer_CirclingGuard` | yes | yes |
| `TestBouncer_JudgeCall_RefusedJudgment` | `TestBouncer_DecisionEscalation`, `TestBouncer_AutoAccept`, `TestBouncer_SoftCapRule`, `TestBouncer_Amendment`, `TestBouncer_Reentry` | yes | yes |
| `TestBouncer_JudgeCall_PreviousLedgerHandling` | `TestBouncer_DecisionEscalation`, `TestBouncer_Reentry`, `TestBouncer_SoftCapRule` | yes | yes |
| `TestBouncer_ReBounceProbesForALiveSeed` | `TestBouncer_UsageRecord`, `TestBouncer_Amendment`, `TestBouncer_EntryProbe_SpecNamesTheJudgesOwnOutputFiles` | yes | yes |
| `TestBouncer_MarkerCompleteness_BothTemplates` | `TestBouncer_ClusterExcludesReachesSeedAndJudgePrompts` | yes | no |
| `TestBouncer_Skip_TrueSpawnsNothingAndApprovesBeforeCommit` | `TestBouncer_Reentry` | yes | yes |
| `TestParseVerdict_Vocabulary` | `TestParseVerdictSpecific` | yes | yes |
| `TestDecideUnconverged` | `TestBouncer_Escalation_RecordedDecision`, `TestBouncer_Circling_MalformedDecisionReturnsStuckAndRunsNoSeam`, `TestBouncer_Circling_SettledAcceptReachedInSettleDegrades` | yes | yes |
| `TestDecideUndecided` | `TestBouncer_AutoAccept`, `TestBouncer_Stalemate`, `TestBouncer_CarriedFindingDeferredAgain` | yes | yes |
| `TestDecideDecisionAccept` | `TestBouncer_DecisionEscalation`, `TestBouncer_AutoAccept` | yes | yes |
| `TestDecideDecisionContinue` | `TestBouncer_DecisionEscalation` | yes | yes |
| `TestDecideJudgeEnd` | `TestBouncer_Clear_NonTriggeringCasesLeaveRunDirUntouched`, `TestBouncer_JudgeCall_ADiedJudgeIsAnInfrastructureFailure`, `TestBouncer_JudgeCall_Degradations` | yes | yes |
| `TestComputeRoundFacts_ClasslessReviewIsAParseErrorRow` | `TestWriteRoundFacts_LensSection` | yes | no |
| `TestComputeRoundFacts_MissingReviewIsAParseErrorRow` | `TestBouncer_SoftCapRule`, `TestWriteRoundFacts_LensSection` | yes | yes |
| `TestBurlerFixProducer_Call_HandsOnAnUnjudgedRound` | `TestBurlerFixProducer_Call_GateFailedAndChangedReviewArchiveTheWholeRound` | yes | yes |
| `TestBurlerReviewProducer_Call_AssistPick` | `TestBurlerReviewProducer_Call_ProfileAndOpts`, `TestBurlerReviewProducer_Call_ProbeFromAttemptRecord` | yes | yes |
| `TestEscalation_StateRoundTrip` | `TestBouncer_AutoAccept` | yes | yes |
| `TestProducers_Flow` | `TestBurlerReviewProducer_Call_ProbeAndResume`, `TestBurlerFixProducer_Call_GateFailedAndChangedReviewArchiveTheWholeRound`, `TestBurlerFixProducer_Call_ProbeAndResume`, `TestMultiLLMProducer_ProbesBeforeArchiving`, `TestCommandProducer`, `TestWebsterProducer_OutcomeStuck`, `TestWeaverProducer`, `TestWebsterProducer_OutcomeDone`, `TestGateFailedReason_NamesAttemptsAndFindingsPath` | yes | yes |
| `TestDecideWebster` | `TestWebsterProducer_CancelledDuringRun_StuckPausedAndErrorBecomeContextError`, `TestWebsterProducer_OtherEngineErrors`, `TestWebsterProducer_OutcomeDone`, `TestWebsterProducer_UnrecognizedOutcome` | yes | yes |
| `TestDecideHalf` | `TestBurlerReviewProducer_Call_FailureExits`, `TestBurlerReviewProducer_Call_ProbeAndResume` | yes | yes |
| `TestBurlerReviewProducer_Call_SeatAskingBeforeTheJudgeLeavesItsAsksToTheBouncer` | `TestBurlerReviewProducer_Call_SettlesParentAskOnAcceptance`, `TestBurlerReviewProducer_Call_ProfileAndOpts`, `TestBurlerReviewProducer_Call_RoundScan` | yes | yes |
| `TestParentAsker_BeforeJudgeAsk_NamesTheRoundsOwnReviewAndFixerReport` | `TestBurlerReviewProducer_Call_ParentAskingRule`, `TestBouncer_JudgeCall_AsksTheParentBeforeJudging`, `TestBurlerReviewProducer_Call_ProfileAndOpts` | yes | yes |
| `TestRoundSeed` | `TestBurlerReviewProducer_Call_ParentRecordOrSeedUnreadable` | yes | yes |
| `TestBurlerReviewProducer_Call_WithoutParentSeatAsksNothing` | `TestBurlerReviewProducer_Call_ProfileAndOpts` | yes | yes |
| `TestBurlerReviewProducer_Call_FailureExitDropsTheRoundsRerunRecord` | `TestBurlerReviewProducer_Call_FailureExits`, `TestBurlerFixProducer_Call_GateFailedAndChangedReviewArchiveTheWholeRound` | yes | yes |
| `TestRecordLocks_SitOutsideTheTrackedRunDirectory` | `TestBouncer_Amendment` | yes | yes |
| `TestWebsterProducer_PendingAuditFindingsBlocksRun` | `TestWebsterProducer_OtherEngineErrors` | yes | no |
| `TestWebsterProducer_NoBridgeInstalled` | `TestWebsterProducer_CancelledDuringRun_StuckPausedAndErrorBecomeContextError` | yes | yes |
| `TestWebsterProducer_ConflictRerouteCapThenRepeatHalts` | `TestWebsterProducer_OutcomeStuck`, `TestBurlerFixProducer_Call_FailureExits` | yes | no |

Deleted:

- `TestBouncer_PromptComposition`: `TestBouncer_JudgeCall_PromptReadsFactsNotArtifacts` and `TestBouncer_SeedCall_HappyPath`; the no-parent sentence is a wording pin.
- `TestBouncer_JudgeCall_PatternDirectiveFailureDegrades`: the pattern rows of `TestBouncer_JudgeCall_Degradations`.
- `TestBouncer_JudgeCall_Verdicts`: `TestBouncer_Flow`, `TestBouncer_JudgeCall_Harvest` and `TestBouncer_JudgeCall_PromptReadsFactsNotArtifacts`.
- `TestBouncer_JudgeCall_PreviousLedgerHandling`: the later-round row of `TestBouncer_Reentry` and `TestBouncer_JudgeCall_PromptReadsFactsNotArtifacts`.
- `TestBouncer_JudgeCall_AttachErrorDegradesWithoutSpawning`: the attach-probe row of `TestBouncer_JudgeCall_Degradations`.
- `TestBouncer_Clear_ApprovedRunDirClearsAndReseeds`: `TestArchiveRunDir` and `TestBouncer_Flow`; the log line is a wording pin.
- `TestBouncer_Clear_EndToEndSequence`: `TestBouncer_Flow`.
- `TestBouncer_SeedDiscriminator_ParsesRatherThanStats`: `TestBouncer_SeedCall_ProbesForALiveSeed`.
- `TestBouncer_ReBounceProbesForALiveSeed`: `TestBouncer_ReBounceDegradesOnAnUndeterminableProbe` and the re-bounce row of `TestBouncer_UsageRecord`.
- `TestBouncer_MarkerCompleteness_BothTemplates`: `TestBouncer_ClusterExcludesReachesSeedAndJudgePrompts`, as the redundancy run reports.
- `TestBouncer_SettleRecordsRoundStart`: the later-round row of `TestBouncer_Reentry`; the no-record cases are past their rule's branch rows.
- `TestBouncer_ConvergedSettle_CallsApproveThenCommit`: `TestBouncer_Flow`.
- `TestBouncer_BlockingNeverCallsApproveOrCommit`: `TestBouncer_Replay_Blocking`.
- `TestBouncer_FailingSeamIsAnError`: `TestBouncer_Reentry` and `TestBouncer_Skip_FailingApproveSkipsCommit`.
- `TestBouncer_Circling_NoDecisionAwaitsNamingBothVerbs`: the circling rows of `TestBouncer_Escalation_AwaitsWithTheRecordAndLeavesItUntouched`.
- `TestBouncer_Circling_RecordedDecision`: the circling rows of `TestBouncer_Escalation_RecordedDecision`.
- `TestBouncer_Circling_AcceptWithFailedCommitResumesByClearingWithoutApprove`: `TestBouncer_Clear_AfterCommitFailureSubsequentCallClears` and `TestBouncer_Reentry`.
- `TestBouncer_Circling_SettledAcceptReachedInSettleDegrades`, `TestBouncer_Circling_MalformedDecisionReturnsStuckAndRunsNoSeam`: the settled and unreadable rows of `TestDecideUnconverged`.
- `TestBouncer_CirclingGuard`: `TestDecideSettleVerdict` and the circling rows of `TestBouncer_Escalation_AwaitsWithTheRecordAndLeavesItUntouched`.
- `TestNewBouncer_RubricProbe`: the absent-rubric row of `TestNewBouncer_ValidationRules` and `TestNewBouncer_AcceptedConfigs`.
- `TestBouncer_Skip_TrueSpawnsNothingAndApprovesBeforeCommit`: the skip rows of `TestBouncer_Reentry`.
- `TestParseVerdict_Vocabulary`: `TestParseVerdictSpecific`.
- `TestBouncer_Verdict_CirclingReturnsAwaitingAndReplaysWithoutSpawning`: `TestBouncer_Escalation_AwaitsWithTheRecordAndLeavesItUntouched` and the replay path of `TestBouncer_SoftCapRule`.
- `TestBouncer_Verdict_CirclingWithLiveJudgeAttachesAndHarvests`, `TestBouncer_EntryProbe_SpecNamesTheJudgesOwnOutputFiles`: `TestBouncer_EntryProbe_AttachedJudgeSettlesInsteadOfClearingOrReplaying`.
- `TestBouncer_Escalation_NoBudgetEscalationReturnsAPlainStuck`: the erroring-seam row of `TestBouncer_AutoAccept` and the below-window row of `TestBouncer_SoftCapRule`.
- `TestBurlerFixProducer_Call_HandsOnAnUnjudgedRound`: the resumed hand-on in `TestBurlerFixProducer_Call_GateFailedAndChangedReviewArchiveTheWholeRound`, as the redundancy run reports.
- `TestBurlerFixProducer_Call_TellsAFixerOverAResumedSessionsReportWhy`: the resumed-death row of `TestBurlerFixProducer_Call_ProbeAndResume`.
- `TestBurlerReviewProducer_Call_AssistPick`: `TestBurlerReviewProducer_Call_ProfileAndOpts` and `TestBurlerReviewProducer_Call_ProbeFromAttemptRecord`, as the redundancy run reports.
- `TestBurlerReviewProducer_Call_RecordsAssistOutcome`: `TestBurlerReviewProducer_Call_RecordsAttempt` and `TestBurlerReviewProducer_Call_AcceptedReviewIsRecorded`.
- `TestBurlerReviewProducer_Call_RecordsRoundFans`: the fan rows of `TestBurlerReviewProducer_Call_ProfileAndOpts` and the failed-write subtest of `TestBurlerReviewProducer_Call_RecordsAttempt`.
- `TestBurlerReviewProducer_Call_HaltReasonReachesTheReviewer`: `TestBurlerReviewProducer_Call_ProfileAndOpts` and the fan rows of `TestBurlerReviewProducer_Call_ProbeAndResume`.
- `TestAcceptanceRecord`: the acceptance-record rows of `TestBurlerReviewProducer_Call_RoundScan` and `TestBurlerReviewProducer_Call_AcceptedReviewIsRecorded`; the other cases are past its rule's branch rows.
- `TestNewBurlerHalfProducers_Validation`: case past its rule's branch rows; only a caller's misuse reaches it.
- `TestBurlerReviewProducer_Call_SeatAskingBeforeTheJudgeLeavesItsAsksToTheBouncer`, `TestParentAsker_BeforeJudgeAsk_NamesTheRoundsOwnReviewAndFixerReport`, `TestBurlerReviewProducer_Call_WithoutParentSeatAsksNothing`: the rows the redundancy run lists for each.
- `TestRoundSeed`: `TestBurlerReviewProducer_Call_ParentRecordOrSeedUnreadable` and the nanosecond row of `TestBurlerReviewProducer_Call_ParentAskingRule`.
- `TestParentAskLine`: wording pin; the filled values are asserted in `TestBurlerReviewProducer_Call_ParentAskingRule`.
- `TestWebsterProducer_PendingAuditFindingsIsStuck`, `TestWebsterProducer_PendingAuditFindingsBlocksRun`: the pending-audit rows of `TestWebsterProducer_OtherEngineErrors`.
- `TestWebsterProducer_AlreadyCancelledContext`, `TestWebsterProducer_NoBridgeInstalled`: the rows of `TestWebsterProducer_CancelledDuringRun_StuckPausedAndErrorBecomeContextError`.
- `TestWebsterProducer_UnrecognizedOutcome`: the unrecognized row of `TestDecideWebster`.
- `TestWebsterProducer_ConflictRerouteCapThenRepeatHalts`: the repeat row of `TestWebsterProducer_OutcomeStuck`, as the redundancy run reports.
- `TestEntryErrAndCancelErr`: the producers' cancellation tests, such as `TestMultiLLMProducer_Cancellation`.
- `TestComputeRoundFacts_ClasslessReviewIsAParseErrorRow`, `TestComputeRoundFacts_MissingReviewIsAParseErrorRow`: `TestWriteRoundFacts_LensSection` and `TestBouncer_SoftCapRule`, as the redundancy run reports.
- `TestComputeRoundFacts_GatingRule`: the round rows of `TestComputeRoundFacts_CountsAndRecurringKeys`.
- `TestWriteRoundFacts_IsDeterministic`: wording pin; the sorted earlier-open keys are asserted by `TestComputeRoundFacts_CountsAndRecurringKeys`.
- `TestFactsPath_IsNotAJudgeOutput`: `TestBouncer_JudgeCall_PromptReadsFactsNotArtifacts`.
- `TestParseProseAndUnknownKey`: the CONVERGED row of `TestParseVerdictSpecific`.
- `TestParseLedger_ClassAndSeverity`: the class and severity rows of `TestParseLedgerSpecific`.
- `TestParseFocusSpecific`: the parse-failure row of `TestReadRoundFocus_DirectivePathOnlyWhenTheFileSaysSomething`; case past its rule's branch rows.
- `TestRenderFocus_RoundTripsThroughParseFocus`: the writer and reader rows of `TestReadRoundFocus_DirectivePathOnlyWhenTheFileSaysSomething`.
- `TestReadRoundFocus_DegradesToTheZeroDirective`, `TestReadRoundFocus_FrontmatterRoundMustMatchItsOwnFilename`: the `Degrades` rows of `TestReadRoundFocus_DirectivePathOnlyWhenTheFileSaysSomething`.
- `TestBouncer_JudgePromptGatesAFirstRaisedKeyWithFirstRaisedGates`: the gating row of `TestBouncer_JudgePromptOffersCirclingOnlyFromTheCheckpoint`.
- `TestInScopeFindings_RefusesAMalformedDecisionFile`: the no-frontmatter row of `TestReadCirclingDecision`.
- `TestRecordCirclingDecision_SecondRecordIsRefused`, `TestRecordCirclingDecision_NotEscalatedWritesNothing`: the refusals in `TestRecordCirclingDecision_WritesPendingFile`.
- `TestEscalation_StateRoundTrip`: the unreadable and live-red rows of `TestReadEscalationFacts`.
- `TestEscalation_AbsentRecord`: the no-decision-file row of `TestPendingCirclingDecision`.
- `TestEscalation_MalformedRecordIsAnError`: the malformed-escalation rows of `TestPendingCirclingDecision`.
- `TestWriteEscalation_RejectsUnknownCause`: case past its rule's branch rows; only a caller's misuse reaches it.
- `TestResolveRound`: the gap row and other rows of `TestReviewRound`.
- `TestResolveRound_NonDirectoryReturnsError`: case past its rule's branch rows.
- `TestBurlerReviewProducer_Call_FailureExitDropsTheRoundsRerunRecord`: `TestBurlerReviewProducer_Call_FailureExits` and `TestBurlerFixProducer_Call_GateFailedAndChangedReviewArchiveTheWholeRound`, as the redundancy run reports.
- `TestRecordLocks_SitOutsideTheTrackedRunDirectory`: `TestBouncer_Amendment`, as the redundancy run reports.
- `TestSettleRoundStart`: the `wantStart` rows of `TestSettleLive`.

Run after the cut, stderr: `redundancy: internal/shedadapters (134 tests)`.

| Test | Covering tests | Removable | Contained module-wide |
|---|---|---|---|
| `TestBouncer_EntryProbe_AttachedJudgeSettlesInsteadOfClearingOrReplaying` | `TestBouncer_UsageRecord`, `TestBouncer_Stalemate`, `TestBouncer_ReBounceDegradesOnAnUndeterminableProbe` | yes | yes |
| `TestBouncer_Flow` | `TestBouncer_DecisionEscalation`, `TestBouncer_AutoAccept`, `TestBouncer_SoftCapRule`, `TestBouncer_Reentry` | yes | no |
| `TestBouncer_JudgeCall_RefusedJudgment` | `TestBouncer_DecisionEscalation`, `TestBouncer_SoftCapRule`, `TestBouncer_AutoAccept`, `TestBouncer_Reentry` | yes | yes |
| `TestDecideUndecided` | `TestBouncer_AutoAccept`, `TestBouncer_Stalemate`, `TestBouncer_CarriedFindingDeferredAgain`, `TestBouncer_Escalation_RecordedDecision` | yes | yes |
| `TestDecideDecisionAccept` | `TestBouncer_DecisionEscalation`, `TestBouncer_AutoAccept` | yes | yes |
| `TestDecideDecisionContinue` | `TestBouncer_DecisionEscalation` | yes | yes |
| `TestDecideJudgeEnd` | `TestBouncer_JudgeCall_ADiedJudgeIsAnInfrastructureFailure`, `TestBouncer_JudgeCall_Harvest`, `TestBouncer_Cancellation_ReturnsErrorAndEmptyPointer` | yes | yes |
| `TestBurlerReviewProducer_Call_AcceptedReviewIsRecorded` | `TestBurlerReviewProducer_Call_ProbeAndResume`, `TestBurlerReviewProducer_Call_ProfileAndOpts`, `TestBurlerFixProducer_Call_FinishedFixIsRecorded` | yes | yes |
| `TestProducers_Flow` | `TestBurlerReviewProducer_Call_ProbeAndResume`, `TestBurlerFixProducer_Call_GateFailedAndChangedReviewArchiveTheWholeRound`, `TestBurlerFixProducer_Call_ProbeAndResume`, `TestMultiLLMProducer_MapsTheLeadResult`, `TestMultiLLMProducer_ProbesBeforeArchiving`, `TestCommandProducer`, `TestWebsterProducer_OutcomeStuck`, `TestWeaverProducer`, `TestWebsterProducer_OutcomeDone`, `TestGateFailedReason_NamesAttemptsAndFindingsPath` | yes | yes |
| `TestWebsterProducer_OutcomeDone` | `TestProducers_Flow`, `TestWebsterProducer_OutcomeStuck`, `TestBurlerFixProducer_Call_GateFailedAndChangedReviewArchiveTheWholeRound` | no | yes |

The candidates left are kept: the card names the flow and tables,
and the others guard a live judge's outputs, a refused judgment or an accepted-review record.

After the cut: 14349 test lines, 134 top-level tests, `tier1` 0 git calls and 2 processes.
