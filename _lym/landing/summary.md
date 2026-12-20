# Cut the shed packages' tests to rule tables and broad flows

The test code has outgrown the production code.
This cuts the tests of `internal/shedadapters`, `internal/loomshed`, `internal/shedrecipe`, `internal/shedengine`,
`internal/shedverbs` and `internal/sheddriver` down to table tests of pure rules and a few broad flows over one shared rig
per package, the way the fabric engine's tests were cut.

No behaviour change is intended.
Production code changes where a decision that only a flow could reach moves into an unexported pure function
in a new file of its package (mostly `*rules.go`), which the caller now asks.
The caller keeps its reads and effects in their former order, so a read that runs only on some branches splits the decision
into ordered stages.
`internal/shedadapters/bouncer.go` shrinks, and its entry in `cmd/lym/filelength_test.go` is lowered to match.

Deleted tests are those a rule row or a flow covers, those that re-check a lower package's answer,
those that pin wording or one past finding, and cases past one row per branch of a rule.
The lists below name each one's holder, or why it has none; where it has none, the assertion is gone.

## Figures

Before is the unchanged packages at `1775c4d8e`; after is this change.
Test lines are `wc -l` over the package's `*_test.go`, and tests are its top-level `func Test` other than `TestMain`.
The `tier1` costs were measured on host septim, before at 2026-12-19T17:10:00+01:00 and after at 2026-12-20T10:41:45+01:00.

| Package | Test lines before | after | Tests before | after | `tier1` git calls before | after | `tier1` processes before | after |
|---|---|---|---|---|---|---|---|---|
| `internal/shedadapters` | 18051 | 14366 | 191 | 134 | 0 | 0 | 2 | 2 |
| `internal/loomshed` | 12046 | 10447 | 97 | 80 | 892 | 721 | 892 | 721 |
| `internal/shedrecipe` | 9696 | 8107 | 120 | 78 | 16 | 16 | 16 | 16 |
| `internal/shedengine` | 9289 | 5982 | 169 | 81 | 2226 | 1853 | 2226 | 1853 |
| `internal/shedverbs` | 8034 | 6541 | 98 | 71 | 138 | 110 | 151 | 123 |
| `internal/sheddriver` | 5602 | 4800 | 40 | 28 | 0 | 0 | 1 | 1 |

## To check by hand

- That a cancelled status file passes the step's read gate is held in `internal/shedengine` by one row alone:
  the `StateCancelled` row of `TestStep_ResumeFromHaltedStates` in `step_test.go`.
- Check that the rule tables in `internal/shedadapters` reach every branch, in particular `TestDecideDecisionRoute`
  in `bouncerdecisionrules_test.go` and `TestDecideSoftCap` in `bouncercaprules_test.go`.

## Deleted tests

### internal/sheddriver

`TestGoDriver_BrokenHaltStores` is renamed `TestGoDriver_HaltIdentityAndStores`.

- `TestDriveNotices`: wording pin; `TestGoDriver_Settle` holds who is notified at which stop.
- `TestStopKeyOf`: `TestConsumeTacklerAttempt` holds the stop key.
- `TestTacklerPrompt`: wording pin; the filled values are asserted in `TestTacklerCall_SpawnPath`.
- `TestTacklerSpec`: the launch spec fields are asserted in `TestTacklerCall_SpawnPath`.
- `TestGoDriver_FailedBoardSyncHandsBackWithNoRestep`: a row of `TestGoDriver_BoundedRowsSettleOnceThenHandBack`.
- `TestClassOf_GateParentStuckIsARunQuestion`: a row of `TestGoDriver_HandBackClassOfAStop`.
- `TestGoDriver_ThirdAgentFailureAtARowIsAKnockOff`:
  the third-launch row of `TestGoDriver_BoundedRowsSettleOnceThenHandBack`.
- `TestGoDriver_WakeRestoresNoLymBound`: the wake row of `TestGoDriver_BoundedRowsSettleOnceThenHandBack`.
- `TestGoDriver_RepeatedFailedHandBacks`:
  `TestCountAtRow`, and the knock-off row of `TestGoDriver_BoundedRowsSettleOnceThenHandBack`.
- `TestGoDriver_HaltCountCountsEarlierStops`:
  the wake and third-launch rows of `TestGoDriver_BoundedRowsSettleOnceThenHandBack`,
  and the dead-driver row of `TestGoDriver_HaltIdentityAndStores`.
- `TestGoDriver_RestartAtABlockedStop`: the open-stop and closed-stop rows of `TestGoDriver_HaltIdentityAndStores`.
- `TestGoDriver_RestartKeepsARecordedEscalationClass`: the escalation row of `TestGoDriver_HaltIdentityAndStores`.
- `TestGoDriver_PreconditionHalt`: the two precondition rows of `TestGoDriver_HaltIdentityAndStores`.

### internal/shedrecipe

- `TestSimpleEntries_UnderfilledEnv`:
  the construction table's refusals; the unread-field cases are past its rule's branch rows.
- `TestWebsterEntry_SeamFields`: the `Implementer` rows of the construction table.
- `TestFinalizeEntry_LandingRejected`: a lower package's own answer.
- `TestLifecycleEntries_HappyPath`, `TestLifecycleEntries_RejectsEmptySlug`,
  `TestLifecycleEntries_RejectsBadScratchDir`, `TestLifecycleEntries_RejectsNilSeams`:
  the construction table's lifecycle rows.
- `TestInnerRunEntry_NilNowIsAccepted`: the construction table's `InnerRun` row.
- `TestInnerRunEntry_PollConfigKeys`, `TestInnerRunEntry_NoticeQuietKey`, `TestInnerRunEntry_DriverExitGraceKey`,
  `TestInnerRunEntry_NoticeProbeKey`: folded into `TestInnerRunEntry_ConfigKeys`.
- `TestPlanWriteEntry_ConstructionFailures`, `TestDiscussionWriteEntry_ConstructionFailures`,
  `TestDarnWriteEntry_ConstructionFailures`, `TestDescribeEntry_ConstructionFailures`: the construction table's rows.
- `TestPlanWriteEntry_HappyPath`, `TestDiscussionWriteEntry_HappyPath`:
  the construction table; the findings-file case moved into each entry's `CallDone` test.
- `TestPRReviewEntry`, `TestRaddleEntries`, `TestRecordSeedEntry`, `TestRecordWriteEntry`, `TestSamplerSessionEntry`:
  the construction table's rows.
- `TestImplementerEntry_WebsterBuildsTheWebsterProducer`:
  `TestImplementerEntry_GuardsElement` asserts the webster producer's type.
- `TestRegistry_DescribeAndDescriptionGate`: `TestResolveGateSpec` and the construction table.
- `TestBurlerHalfEntries_StrictUnknownKeys`: the construction table's `BurlerReview` and `BurlerFix` rows.
- `TestBurlerHalfEntries_RelativePathException`:
  `TestBurlerReviewEntry_ProfileMapping`; the absolute value is past its rule's branch rows.
- `TestBouncerEntry_ArtifactPathsResolveUnderAnchorPath`:
  `TestBouncerEntry_Subject` asserts the path under the anchor.
- `TestBouncerEntry_ReportNamePinning`: `TestBouncerEntry_ApproveSeam` reaches the judge over `round-1-review.md`.
- `TestBouncerEntry_ReportNameKeyRejected`: a past finding with no kept break.
- `TestResolveGateSpec_AbsentKeyIsUngated`, `TestResolveGateSpec_CleanRequiresAbsoluteWorktreeRoot`,
  `TestResolveGateSpec_ListOrderAndPassOnCap`, `TestResolveGateSpec_OtherNamesCarryNoFinal`,
  `TestResolveGateSpec_PlanGatesRequirePlanIndex`: rows of `TestResolveGateSpec`.
- `TestResolveGateSpec_RedFirstEntryMayHoldAndCarriesAFinal`,
  `TestResolveGateSpec_RedFirstRendersTheCallOfTheRowsOwnGateKey`, `TestResolveGateSpec_RedFirstRequiresItsEnv`,
  `TestResolveGateSpec_Rejections`: rows of `TestResolveGateSpec`.
- `TestResolveGateSpec_UnknownNameListsTheLegalValues`, `TestResolveGateSpec_ValidOneEntryPerVocabularyName`,
  `TestResolveGateSpec_VerifyRequiresAbsoluteEnvRoots`, `TestResolveGateSpec_ZeroAttemptsEntryStillResolves`:
  rows of `TestResolveGateSpec`.
- `TestEveryEntry_RejectsUnknownConfigKey`: the unknown-key rows of `TestEveryEntry_Construction`.
- `TestGateCapableEntries_RejectLeftoverOldKeys`: the leftover-key rows of `TestResolveGateSpec`.

### internal/shedengine

- `TestStep_RoutedStuckReadsAsBounce`, `TestStep_SelfBounceReadsBouncedToItself`:
  the bounce row of `TestComposeActivity`.
- `TestStep_HaltsReadStuckAndResumeKeepsIt`: the halted-state row of `TestComposeActivity`.
- `TestRun_AwaitingHaltsWithReason`:
  the awaiting row of `TestDecideOutcome` and the entered-row case of `TestStep_EntryGate`.
- `TestStep_AwaitingThenStepRecallsSameProducer`: the entered-row case of `TestStep_EntryGate`.
- `TestRun_AwaitingDoesNotSpendBounceBudget`: the awaiting row added to `TestEpisodeStuckCount_Boundaries`.
- `TestStep_AwaitingStatusPassesReadGate`: the `StateAwaiting` row of `TestStep_ResumeFromHaltedStates`.
- `TestOriginParentRunStatus_ReadsTheTakeover`, `TestUpstreamRunUnfinished`:
  subtests of `TestRejectedRecordsPush_ReadsTheTakeover`.
- `TestStep_AwaitingWithoutNoticeOmitsField`, `TestStep_NonAwaitingOutcomesLeaveNoticeAbsent`:
  `TestStep_AwaitingPersistsAndReturnsParentNotice`.
- `TestStep_ExemptStuckRoutesAndPersistsFlag`: `TestStep_ExemptStuckFoldsIntoOneEntry`.
- `TestStep_ExemptStuckInterleavedWithinBudget`, `TestStep_ExemptStuckAfterBudgetFullySpent`:
  the exempt row of `TestDecideOutcome` and `TestEpisodeStuckCount_FoldedEqualsUnfolded`.
- `TestStep_ExemptStuckWithoutOnStuckStillBlocks`: the no-route rows of `TestDecideOutcome`.
- `TestStep_NonStuckOutcomeIgnoresBudgetExempt`, `TestStep_VerdictsNeverClassify`: a case past its rule's branch rows.
- `TestHistoryEntry_MissingBudgetExemptDecodesAndCounts`, `TestHistoryEntry_FoldFieldsOmittedWhenZero`,
  `TestStatus_JSONRoundTrip`: a lower package's own answer, the JSON codec.
- `TestGoto_StepResumesAtTarget`: the goto move of `TestRunFlow` and the entered row of `TestGoto_MovesBlockedRunToTarget`.
- `TestGoto_BlockedRunAdmitsOnlyEarlierRows`: the rows of `TestGotoAdmitted`.
- `TestStep_RerouteMovesToTargetAndEndsTargetSegmentEpisode`:
  `TestRunFlow` and the reroute rows of `TestEpisodeStuckCount_Boundaries`.
- `TestRun_CommitStatusCalledOnEveryWritePath`, `TestRun_CommitStatusReceivesTransitionProducerAndState`,
  `TestStep_StartWriteNamesTheFirstRow`: `TestStep_StartWriteWithAnEntryGatedFirstRow`.
- `TestRun_CommitStatusNilIsSilentNoOp`: `TestRunFlow`.
- `TestRun_PauseRequestedMidList`: `TestRun_ExternalWriteSurvivesPersist`.
- `TestRun_ResumeAfterPause`: the paused moves of `TestRunFlow`.
- `TestRun_CancelledBetweenProducers`: the cancelled case of `TestStep_PauseRequested`.
- `TestRun_CancelledDuringProducerCall`: `TestStep_CancelledContextWithProducerError`.
- `TestRun_CrashRecovery`: `TestStep_ResumeClearsTransient`.
- `TestRun_ResumeAfterHalt`: `TestStep_ResumeFromHaltedStates`.
- `TestRun_ResumeWritesRunningBeforeCallingTheProducer`:
  the halted rows of `TestStep_ResumeFromHaltedStates`, which read the status during the producer call.
- `TestRun_AlreadyRunningStateWritesNothingExtra`: the running row of `TestResumeWriteDue` holds the decision.
- `TestRun_RerunIdempotence`, `TestRun_RerunResultEquality`, `TestRun_RerunWithChangedProducerList`:
  `TestStep_AlreadyDone`, whose status now names a row the list no longer holds.
- `TestRun_ProductPassthrough`: `TestRun_ExternalWriteSurvivesPersist`.
- `TestRun_PersistFailure`: `TestRun_StatusFileDeletedMidRun`.
- `TestRun_CurrentProducerNotFound`: `TestStep_UnknownCurrentProducerNamesGoto`.
- `TestRun_MalformedStatusFile`, `TestRun_UnknownTopLevelKeyBeforeRead`:
  a lower package's own answer, `internal/state`'s codec.
- `TestRun_LockAlreadyHeld`, `TestStep_LockReleasedBetweenCalls`: `TestStep_ErrShedBusy`.
- `TestRun_LockParentCreation`, `TestStep_PreamblePreparesLockDirs`: `TestLockedCheck_RefusesUnderTheRunLock`.
- `TestRun_SameLockPathIsValidationError`, `TestStep_ValidateFailsBeforeTouchingLock`: the rows of `TestShed_Validate`.
- `TestState_Valid`: `TestRun_UnrecognisedState`, and the `StateCancelled` row of `TestStep_ResumeFromHaltedStates`.
- `TestStepRunEquivalence`, `TestRun_HappyPath`, `TestRun_CompletionTerminalValues`,
  `TestStep_DoneWithNonEmptyOnDone`, `TestStep_DoneWithEmptyOnDone`: `TestRunFlow`.
- `TestRun_EmptyOnDoneFinishesFromNonLastPosition`, `TestRun_OnDoneSkipsForward`, `TestRun_OnDoneRoutesBackward`:
  the chains of `TestRunFlow`.
- `TestRun_UnconditionalRecall`: a past finding with no kept break.
- `TestRun_StuckWithOnStuckTarget`, `TestStep_StuckWithinBudget`:
  `TestRunFlow` and `TestRun_BudgetHaltNamesTheStuckThatRoutedThere`.
- `TestRun_StuckWithNoTarget`: the no-route rows of `TestDecideOutcome`, one added over a spent budget.
- `TestStep_StuckWithNoOnStuck`, `TestRun_StuckReasonReachesResult`: `TestStep_StuckReasonPersistence`.
- `TestRun_BounceBudgetExhaustion`, `TestStep_StuckAtBudgetBoundary`:
  the budget rows of `TestDecideOutcome` and `TestStep_BudgetHaltResumeGrantsOneBudget`.
- `TestRun_MaxBouncesZeroResolvesToDefault`, `TestRun_MaxBouncesInheritance`: `TestBounces_CountAndBudgetInheritance`.
- `TestRun_EpisodeBudgetIndependenceAcrossProducers`, `TestRun_EpisodeIgnoresOtherProducersDoneEntry`,
  `TestRun_StuckAttributionIgnoresOtherProducersEntries`: the other-row rows of `TestEpisodeStuckCount_Boundaries`.
- `TestRun_EpisodeResetsOnProducersOwnDone`, `TestRun_FailurePathDoneEntryTerminatesEpisode`:
  the own-done row added to `TestEpisodeStuckCount_Boundaries`.
- `TestRun_BudgetDerivedFromPreExistingHistoryAcrossInvocations`, `TestRun_NeverPassingGateAccumulatesAllTime`,
  `TestRun_BlockPathArithmetic`: the capped and unbroken-episode rows of `TestEpisodeStuckCount_Boundaries`
  and `TestStep_BudgetHaltResumeGrantsOneBudget`.
- `TestRun_ProducerError`: `TestStep_TransientClassification`, which now asserts the persisted error,
  and `TestStep_NoOutcomeErrorKeepsEmptyHistoryAnArray`.
- `TestStep_ProducerHardErrorHealthyContext`: `TestStep_TransientClassification`.
- `TestStep_EmptyOutcomeWithError`: `TestStep_NoOutcomeErrorKeepsEmptyHistoryAnArray`.
- `TestStep_UnrecognisedOutcome`: `TestRun_UnrecognisedOutcome`.
- `TestStep_EmptyCurrentProducerStartsAtTheFirstRow`,
  `TestStep_EmptyCurrentProducerOnAGatedFirstRowKeepsTheRowWhenItHalts`:
  `TestStep_StartWriteWithAnEntryGatedFirstRow`.
- `TestRowAt`: the empty-producer row of `TestProgressAt`.
- `TestStep_MissingStatusFileNamesSeeding`:
  `TestGoto_MissingStatusFileWayForward` and `TestStep_ToldMissingStatusWayForward`.
- `TestStep_BouncingStuckKeepsItsReasonOutOfTheError`: `TestRun_BudgetHaltNamesTheStuckThatRoutedThere`.
- `TestStep_BudgetArmIgnoresProducerReason`: `TestStep_BudgetHaltResumeGrantsOneBudget`.
- `TestAppendOrFold_FoldThenDoneThenStuckAppendsFresh`, `TestStep_CountedAndExemptStucksDoNotFold`,
  `TestStep_AwaitingEndsAFold`: the rows of `TestAppendOrFold_Appends`.
- `TestStep_FoldRecomposesActivityLast`, `TestStep_FoldingStepCommitsOnce`,
  `TestStep_NoVerdictWriteCarriesActivityLastAfterFold`: `TestStep_ExemptStuckFoldsIntoOneEntry`.
- `TestStep_RepeatedBlockingHaltFolds`: the one-cause row of `TestStep_StuckCauseOnItsEntry`.

### internal/shedverbs

- `TestStepCmd_PreStepErrorReachesKindAndSkipsBuildShed`:
  the `PreStepError` row of `TestStepCmd_ErrorEnvelopesCarryLocations`.
- `TestStepCmd_BusyTreatment`: the held-run-lock row of `TestVerbsFlow` and `TestStepRefusal`.
- `TestStepCmd_ProducerHardErrorReachesKindProducer`, `TestRunCmd_ProducerHardError`:
  the producer-error rows of `TestStepCmd_ErrorEnvelopesCarryLocations`
  and `TestRunCmd_PostRunRunsOnErrorPathBeforeEnvelope`.
- `TestStepCmd_PostStepOrderingAndScope`:
  the success subtest of `TestStepCmd_AfterStep` holds the order; the never-called cases are past its rule's branch rows.
- `TestStepCmd_SuccessEnvelopeEchoesLocations`:
  the full key set of `TestStepCmd_ShortEnvelopeOnStdoutFullEnvelopeInRecord`.
- `TestStepCmd_SuccessEnvelopeCarriesIdentityAndProgress`:
  its caller rows are `TestStepCmd_ResumeRecordsCaller`; progress is in `TestVerbsFlow`.
- `TestStepCmd_TraceFileHoldsBoundaryRecords`: a wording pin of the log messages.
- `TestStepCmd_NoStepsDirKeepsNoRecords`, `TestStepRecords_NothingUnderStatusTree`:
  `TestStepCmd_RecordWriteFailureLeavesEnvelopeUnchanged`; the rest is past its rule's branch rows.
- `TestRunCmd_SuccessEnvelope`: the run row of `TestVerbsFlow`.
- `TestGotoCmd_PassingPreGotoMoves`: `TestGotoCmd_MovesBlockedRunOntoRow`; a passing hook is past its rule's branch rows.
- `TestGotoCmd_PassesToldWayForwardTexts`:
  renamed `TestGotoCmd_PassesToldGuard`; the told way-forward texts are wording pins.
- `TestStatusCmd_NonTerminalPrintsEnvelope`, `TestStatusCmd_JSONFlagPrintsEnvelopeOnTerminal`:
  the found envelope of `TestStatusCmd_FoundEnvelope_GenericCore`.
- `TestStatusCmd_AbsentFile_FoundFalse`, `TestStatusCmd_OwnJSONFlagRunsUnderGlobalJSONHelp`,
  `TestStatusCmd_AbsentLockDirReadsWithoutCreatingIt`:
  `TestStatusCmd_AbsentFileOnTerminalStillReportsEnvelope`; a past finding with no kept break.
- `TestStatusCmd_WatchAgainstAbsentFile_ReturnsDispositionImmediately`: `TestStatusCmd_AbsentFile_Refuse`.
- `TestStatusCmd_LastStepCarriesBuildIdentity`: `TestLastStepOf_BuildIdentity`.
- `TestStatusCmd_FoundEnvelope_IdleGaps`: `TestIdleGapsOf` and `TestStatusCmd_FoundEnvelope_GenericCore`.
- `TestStatusCmd_FoundEnvelope_RunIDAndProgress`: the status rows of `TestVerbsFlow`.
- `TestStatusCmd_ErrorEnvelopesCarryTraceDirOnly`, `TestStatusCmd_TraceDirMatchesOverride`,
  `TestStatusCmd_WaitingErrorVerbatim`: cases past their rule's branch rows.
- `TestUnavailableLine_DedupesAcrossPolls`:
  the unavailable row of `TestPrintStatusLinesOnChange_LineSequences`.
- `TestEnsureStatusLockDir_ErrorReusesToldPrefix`, `TestRenderStatusLine_ProducerReasonReachesWait`: wording pins.
- `TestLoop_TransientRestepOnce`: the re-step row of `TestLoop_RunsUntilStopAndPrintsOneEnvelope`,
  `TestLoop_ClassLeftToTheDriverIsNotRestepped` and `TestDecideChildStop`.
- `TestStderrExcerpt`: the step stderr clause of `TestUntilStop_DeadLoopStopsLoopExited`.
- `TestLoopReadFailuresLogOncePerEpisode`: a past finding about log levels with no kept break.
- `TestLoopIntegration_ASignalledChildStaysRecordedInFlight`, `TestLoopIntegration_ChildTreeDiesWithLoop`,
  `TestLoopIntegration_KeeperWaitsThroughATerminatingSignal`, `TestLoopIntegration_PanicKillsTheInFlightStepTree`,
  `TestLoopIntegration_ProcessExitsAreMarked`: the rows of `TestLoopIntegration_ProcessTree`.

### internal/loomshed

- `TestGateRows_StopsNameAWayForward`: way-forward wording pins; the stops and re-steps are in `TestDarnWrite_Call`,
  `TestWriteRows`, `TestWebsterProducer_Call` and `TestWeaverProducer_Call`.
- `TestNewPlanGate_ParsePlanSplit`: the parser's own findings;
  the findings and returned-error split are the absent-overview and read-fault rows of `TestNewPlanGate`.
- `TestDiscussionGate_FailureSurfacesItsFindings`, `TestPlanGate_FailureSurfacesItsFindings`:
  the warn-line rows of `TestNewDiscussionGate` and `TestNewPlanGate`.
- `TestBatcherRows_StuckSurfacesTheBatcherError`:
  the warn line is asserted in the batcher-error row of `TestWebsterProducer_Call`.
- `TestEntryErr`, `TestCancelErr`, `TestCancellation_RealProducersReturnErrorNotStuck`: the cancelled-context rows of
  `TestWebsterProducer_Call`, `TestWeaverProducer_Call` and `TestRecordSeed_Call`.
- `TestRealignCardCount`: the re-align cap rows of `TestDependencyAwait_Call_Stucks`.
- `TestDependencyAwait_Call_ResumesAfterTheMerge`: the merged-tip rows of `TestDecideAwait`.
- `TestValidatePlan_AheadSnapshots`, `TestValidatePlan_AheadSkipDropsScope`:
  the rows of `TestValidatePart_AheadSnapshots` and `TestValidatePlan_AheadSnapshotRead`.
- `TestValidatePlan_AheadMemberGlyph`: a lower package's own answer, the glyph resolver's.
- `TestDiscussionWrite_Call`, `TestPlanWrite_Call`: rows of `TestWriteRows`.
- `TestDiscussionWrite_NilCommitSeamIsANamedError`, `TestPlanWrite_NilCommitSeamIsANamedError`:
  the no-commit-seam rows of `TestWriteRows`.
- `TestDiscussionWrite_PassesStuckReasonThrough`, `TestPlanWrite_PassesStuckReasonThrough`:
  the stuck rows of `TestWriteRows`.
- `TestSeed_OtherFailureDoesNotMatchErrSeedExists`: a case past its rule's branch rows.
- `TestSamplerSession_UnsetSeam`: a case past its rule's branch rows.
- `TestRedFirstGate_FinalOnTheHeldTreeFailsFromTheHoldWithoutRunningTheCheck`,
  `TestRedFirstGate_HoldRunsNothingUntilACommitOrTheRecordLands`,
  `TestRedFirstGate_VerdictPerLabelRecordAndExitCode`:
  `TestRedFirstGate_GitCases`, `TestDecideRedFirstExempt` and `TestDecideRedFirstRun`.
- `TestUndoCleanGate`: the undo-gate row of `TestCleanGate`.
- `TestVerifyGate_Scenario`, `TestVerifyGate_RoundScenario`: `TestVerifyGate_Flow`.

### internal/shedadapters

- `TestBouncer_PromptComposition`: `TestBouncer_JudgeCall_PromptReadsFactsNotArtifacts`
  and `TestBouncer_SeedCall_HappyPath`; the no-parent sentence is a wording pin.
- `TestBouncer_JudgeCall_PatternDirectiveFailureDegrades`: the pattern rows of `TestBouncer_JudgeCall_Degradations`.
- `TestBouncer_JudgeCall_Verdicts`: `TestBouncer_Flow`, `TestBouncer_JudgeCall_Harvest`
  and `TestBouncer_JudgeCall_PromptReadsFactsNotArtifacts`.
- `TestBouncer_JudgeCall_PreviousLedgerHandling`:
  the later-round row of `TestBouncer_Reentry` and `TestBouncer_JudgeCall_PromptReadsFactsNotArtifacts`.
- `TestBouncer_JudgeCall_AttachErrorDegradesWithoutSpawning`:
  the attach-probe row of `TestBouncer_JudgeCall_Degradations`.
- `TestBouncer_Clear_ApprovedRunDirClearsAndReseeds`:
  `TestArchiveRunDir` and `TestBouncer_Flow`; the log line is a wording pin.
- `TestBouncer_Clear_EndToEndSequence`: `TestBouncer_Flow`.
- `TestBouncer_SeedDiscriminator_ParsesRatherThanStats`: `TestBouncer_SeedCall_ProbesForALiveSeed`.
- `TestBouncer_ReBounceProbesForALiveSeed`:
  `TestBouncer_ReBounceDegradesOnAnUndeterminableProbe` and the re-bounce row of `TestBouncer_UsageRecord`.
- `TestBouncer_MarkerCompleteness_BothTemplates`: `TestBouncer_ClusterExcludesReachesSeedAndJudgePrompts`.
- `TestBouncer_SettleRecordsRoundStart`:
  the later-round row of `TestBouncer_Reentry`; the no-record cases are past their rule's branch rows.
- `TestBouncer_ConvergedSettle_CallsApproveThenCommit`: `TestBouncer_Flow`.
- `TestBouncer_BlockingNeverCallsApproveOrCommit`: `TestBouncer_Replay_Blocking`.
- `TestBouncer_FailingSeamIsAnError`: `TestBouncer_Reentry` and `TestBouncer_Skip_FailingApproveSkipsCommit`.
- `TestBouncer_Circling_NoDecisionAwaitsNamingBothVerbs`:
  the circling rows of `TestBouncer_Escalation_AwaitsWithTheRecordAndLeavesItUntouched`.
- `TestBouncer_Circling_RecordedDecision`: the circling rows of `TestBouncer_Escalation_RecordedDecision`.
- `TestBouncer_Circling_AcceptWithFailedCommitResumesByClearingWithoutApprove`:
  `TestBouncer_Clear_AfterCommitFailureSubsequentCallClears` and `TestBouncer_Reentry`.
- `TestBouncer_Circling_SettledAcceptReachedInSettleDegrades`,
  `TestBouncer_Circling_MalformedDecisionReturnsStuckAndRunsNoSeam`:
  the settled and unreadable rows of `TestDecideUnconverged`.
- `TestBouncer_CirclingGuard`: `TestDecideSettleVerdict`
  and the circling rows of `TestBouncer_Escalation_AwaitsWithTheRecordAndLeavesItUntouched`.
- `TestNewBouncer_RubricProbe`:
  the absent-rubric row of `TestNewBouncer_ValidationRules` and `TestNewBouncer_AcceptedConfigs`.
- `TestBouncer_Skip_TrueSpawnsNothingAndApprovesBeforeCommit`: the skip rows of `TestBouncer_Reentry`.
- `TestParseVerdict_Vocabulary`: `TestParseVerdictSpecific`.
- `TestBouncer_Verdict_CirclingReturnsAwaitingAndReplaysWithoutSpawning`:
  `TestBouncer_Escalation_AwaitsWithTheRecordAndLeavesItUntouched` and the replay path of `TestBouncer_SoftCapRule`.
- `TestBouncer_Verdict_CirclingWithLiveJudgeAttachesAndHarvests`,
  `TestBouncer_EntryProbe_SpecNamesTheJudgesOwnOutputFiles`:
  `TestBouncer_EntryProbe_AttachedJudgeSettlesInsteadOfClearingOrReplaying`.
- `TestBouncer_Escalation_NoBudgetEscalationReturnsAPlainStuck`:
  the erroring-seam row of `TestBouncer_AutoAccept` and the below-window row of `TestBouncer_SoftCapRule`.
- `TestBurlerFixProducer_Call_HandsOnAnUnjudgedRound`:
  the resumed hand-on in `TestBurlerFixProducer_Call_GateFailedAndChangedReviewArchiveTheWholeRound`.
- `TestBurlerFixProducer_Call_TellsAFixerOverAResumedSessionsReportWhy`:
  the resumed-death row of `TestBurlerFixProducer_Call_ProbeAndResume`.
- `TestBurlerReviewProducer_Call_AssistPick`:
  `TestBurlerReviewProducer_Call_ProfileAndOpts` and `TestBurlerReviewProducer_Call_ProbeFromAttemptRecord`.
- `TestBurlerReviewProducer_Call_RecordsAssistOutcome`:
  `TestBurlerReviewProducer_Call_RecordsAttempt` and `TestBurlerReviewProducer_Call_AcceptedReviewIsRecorded`.
- `TestBurlerReviewProducer_Call_RecordsRoundFans`: the fan rows of `TestBurlerReviewProducer_Call_ProfileAndOpts`
  and the failed-write subtest of `TestBurlerReviewProducer_Call_RecordsAttempt`.
- `TestBurlerReviewProducer_Call_HaltReasonReachesTheReviewer`:
  `TestBurlerReviewProducer_Call_ProfileAndOpts` and the fan rows of `TestBurlerReviewProducer_Call_ProbeAndResume`.
- `TestAcceptanceRecord`: the acceptance-record rows of `TestBurlerReviewProducer_Call_RoundScan`
  and `TestBurlerReviewProducer_Call_AcceptedReviewIsRecorded`; the other cases are past its rule's branch rows.
- `TestNewBurlerHalfProducers_Validation`: case past its rule's branch rows; only a caller's misuse reaches it.
- `TestBurlerReviewProducer_Call_SeatAskingBeforeTheJudgeLeavesItsAsksToTheBouncer`:
  `TestBurlerReviewProducer_Call_SettlesParentAskOnAcceptance`, `TestBurlerReviewProducer_Call_ProfileAndOpts`
  and `TestBurlerReviewProducer_Call_RoundScan`.
- `TestParentAsker_BeforeJudgeAsk_NamesTheRoundsOwnReviewAndFixerReport`:
  `TestBurlerReviewProducer_Call_ParentAskingRule`, `TestBouncer_JudgeCall_AsksTheParentBeforeJudging`
  and `TestBurlerReviewProducer_Call_ProfileAndOpts`.
- `TestBurlerReviewProducer_Call_WithoutParentSeatAsksNothing`: `TestBurlerReviewProducer_Call_ProfileAndOpts`.
- `TestRoundSeed`: `TestBurlerReviewProducer_Call_ParentRecordOrSeedUnreadable`
  and the nanosecond row of `TestBurlerReviewProducer_Call_ParentAskingRule`.
- `TestParentAskLine`: wording pin; the filled values are asserted in `TestBurlerReviewProducer_Call_ParentAskingRule`.
- `TestWebsterProducer_PendingAuditFindingsIsStuck`, `TestWebsterProducer_PendingAuditFindingsBlocksRun`:
  the pending-audit rows of `TestWebsterProducer_OtherEngineErrors`.
- `TestWebsterProducer_AlreadyCancelledContext`, `TestWebsterProducer_NoBridgeInstalled`:
  the rows of `TestWebsterProducer_CancelledDuringRun_StuckPausedAndErrorBecomeContextError`.
- `TestWebsterProducer_UnrecognizedOutcome`: the unrecognized row of `TestDecideWebster`.
- `TestWebsterProducer_ConflictRerouteCapThenRepeatHalts`: the repeat row of `TestWebsterProducer_OutcomeStuck`.
- `TestEntryErrAndCancelErr`: the producers' cancellation tests, such as `TestMultiLLMProducer_Cancellation`.
- `TestComputeRoundFacts_ClasslessReviewIsAParseErrorRow`, `TestComputeRoundFacts_MissingReviewIsAParseErrorRow`:
  `TestWriteRoundFacts_LensSection` and `TestBouncer_SoftCapRule`.
- `TestComputeRoundFacts_GatingRule`: the round rows of `TestComputeRoundFacts_CountsAndRecurringKeys`.
- `TestWriteRoundFacts_IsDeterministic`:
  wording pin; the sorted earlier-open keys are asserted by `TestComputeRoundFacts_CountsAndRecurringKeys`.
- `TestFactsPath_IsNotAJudgeOutput`: `TestBouncer_JudgeCall_PromptReadsFactsNotArtifacts`.
- `TestParseProseAndUnknownKey`: the CONVERGED row of `TestParseVerdictSpecific`.
- `TestParseLedger_ClassAndSeverity`: the class and severity rows of `TestParseLedgerSpecific`.
- `TestParseFocusSpecific`: the parse-failure row of `TestReadRoundFocus_DirectivePathOnlyWhenTheFileSaysSomething`;
  case past its rule's branch rows.
- `TestRenderFocus_RoundTripsThroughParseFocus`:
  the writer and reader rows of `TestReadRoundFocus_DirectivePathOnlyWhenTheFileSaysSomething`.
- `TestReadRoundFocus_DegradesToTheZeroDirective`, `TestReadRoundFocus_FrontmatterRoundMustMatchItsOwnFilename`:
  the `Degrades` rows of `TestReadRoundFocus_DirectivePathOnlyWhenTheFileSaysSomething`.
- `TestBouncer_JudgePromptGatesAFirstRaisedKeyWithFirstRaisedGates`:
  the gating row of `TestBouncer_JudgePromptOffersCirclingOnlyFromTheCheckpoint`.
- `TestInScopeFindings_RefusesAMalformedDecisionFile`: the no-frontmatter row of `TestReadCirclingDecision`.
- `TestRecordCirclingDecision_SecondRecordIsRefused`, `TestRecordCirclingDecision_NotEscalatedWritesNothing`:
  the refusals in `TestRecordCirclingDecision_WritesPendingFile`.
- `TestEscalation_StateRoundTrip`: the unreadable and live-red rows of `TestReadEscalationFacts`.
- `TestEscalation_AbsentRecord`: the no-decision-file row of `TestPendingCirclingDecision`.
- `TestEscalation_MalformedRecordIsAnError`: the malformed-escalation rows of `TestPendingCirclingDecision`.
- `TestWriteEscalation_RejectsUnknownCause`: case past its rule's branch rows; only a caller's misuse reaches it.
- `TestResolveRound`: the gap row and other rows of `TestReviewRound`.
- `TestResolveRound_NonDirectoryReturnsError`: case past its rule's branch rows.
- `TestBurlerReviewProducer_Call_FailureExitDropsTheRoundsRerunRecord`: `TestBurlerReviewProducer_Call_FailureExits`
  and `TestBurlerFixProducer_Call_GateFailedAndChangedReviewArchiveTheWholeRound`.
- `TestRecordLocks_SitOutsideTheTrackedRunDirectory`: `TestBouncer_Amendment`.
- `TestSettleRoundStart`: the `wantStart` rows of `TestSettleLive`.

## Merge danger

**Door:** two-way
**Blast radius:** shed
