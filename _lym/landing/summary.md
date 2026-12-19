# Replace board, creel and Slack narrow tests with broad flows

The test code of the board, creel and Slack packages had rules that could only be proven through a running loop,
a real hub or git.
This change cuts those tests the way `internal/fabricengine`'s were cut:

- Rules that sat inside functions doing reads and writes are now unexported pure functions in the same package,
  with table tests.
- Each package has a few broad flows, over a shared rig, that prove reads, rules and effects wire together.
- Narrow tests that a table row or a kept flow covers are deleted.

Behaviour, refusal wording and the exported API are meant to be unchanged.

## Production changes

- `internal/boardengine`: the hold write's standing and repeat judgement, the sync step's progress rule
  and the owed-push entry check are pure functions.
- `internal/boardcli`: the run-settings caller refusals are one function, `judgeRunSettingsCaller`,
  which names the board read due next, so reads happen only as needed and in the same order.
  The intake listing split, import step and close refusal are pure too.
- `internal/creelengine`: the tented-send judgements, the delivery and hook-wake decisions and the mail verb checks
  are pure functions, the last in the new `mailrules.go`.
  `verbs.go`'s file-length ratchet drops to match.
- `internal/slackengine`: the retry, retention, drop-at-cap, relay lock wait, first-read
  and channel-ensure decisions are pure functions.
- `internal/boardengine`, `internal/boardcli` and `internal/creelcli` each gain a test capping their fixture builder
  call sites, so hub copies do not creep back.
- `judgeHoldWrite` joins the test-only allowlist beside `WriteHold`, which calls it.

## Figures

Test lines are `wc -l` over each package's `*_test.go` files.
Git calls are those of each package's whole tier1 run.

| Package | Test lines before | Test lines after | Tier1 git calls before | Tier1 git calls after |
| --- | --- | --- | --- | --- |
| `internal/boardengine` | 20611 | 20279 | 3259 | 3482 |
| `internal/boardengine/boardtest` | 749 | 483 | 196 | 0 |
| `internal/boardcli` | 5294 | 5019 | 245 | 245 |
| `internal/creelengine` | 12149 | 12434 | 0 | 0 |
| `internal/creelcli` | 6861 | 6723 | 356 | 343 |
| `internal/slackengine` | 10051 | 10367 | 0 | 0 |

`internal/creelengine` and `internal/slackengine` grew: the new tables and rigs outweigh what was deleted there.

Test baselines are raised for these packages:

- `internal/boardengine`: its tier1 git calls rose, as the broad flows and verb-family tables replace narrow tests
  and keep their rows.
- `internal/boardcli`: the new `TestJudgeRunSettingsCaller`.
- `internal/creelengine`: the new tier0 tables `TestTentingRules` and `TestDeliveryAction`.
- `internal/creelcli`: the new group subtest `TestCreelCLI/on one shared hub and daemon`, which adds no behaviour.
- `internal/slackengine`: the new tables `TestLoopWait` and `TestOperatorMentionsDue`.

## Rule map

Each entry names where a rule family is now held, and the tests, subtests and cases it replaces.

### `internal/boardengine`

- **Sync**, `TestSyncFlow`:
  - `TestSync_Scenario`: `stepSyncSkipPushCommitsLocallyButDoesNotPush`, `stepSyncDirtyBoardCommitsAndPushes`,
    `stepSyncGitignoreIgnoresManifest`, `stepSyncConcurrentCallSerializesOnBoardPushLock`,
    `stepPusherSyncLeavesThePushOwedWhileThePushLockStaysHeld`,
    `stepPusherSyncLeavesThePushOwedWhileTheWriteLockStaysHeld`,
    `stepSyncBoardWriteCommitsEveryFileItMadeWithNoLockFile`.
  - `boardtest`'s `TestSync`: `CommitsAndPushes`, `CoalescesBurstIntoOneCommit`, `CleanTreeIsNoOp`,
    `IgnoresLockfiles`, `SkipGitIsNoOp`, `SkipPushCommitsLocallyOnly`, `NothingPendingSkipsPushEntirely`.
- **Writers**, `TestConcurrentWriterFlow`, `TestJudgeHoldWrite`, `TestBoardWrite_PullAndPushOutcomes`
  and `TestRegistryCheck`:
  - `TestHoldWrites`: `FixHoldRejectedOverATakeHoldRefusesNamingTheOtherMachine`,
    `ClearHoldWhoseReplayLostItsRemovalRefuses`, `AnAdoptItsFixItsClearAndAPlainHoldEachLandOnOriginBeforeTheyReturn`,
    `TwoClonesAdoptingTheSameBeamEndWithOneOwnerAndTheLoserRefusesNamingTheWinner`,
    `ARejectedPushMeetingNoNewHoldReplaysAndLands`.
  - `TestSetOwners`: `ABeamOwnerIsCommittedWithTheRenderAndPushed`, `Refusal_UnreachableOriginAtPull`,
    `Refusal_TransportFailureAtPush`, `Refusal_DirtyPull`, `CompetingWriteLosesToOrigins`,
    `ReplaceSetSelectsAfterThePull`, `DeferredPush_RetriedPushLands`,
    `DeferredPush_OwnerPushHeldPastItsRetryLandsThroughABoardSync`,
    `DeferredPush_OwnerSyncWhoseLockStaysHeldIsRetried`, `DeferredPush_ClaimPushStillAheadIsKeptForTheBoardPusher`.
  - `TestRegisterMachine`, and `SkipGitWritesTheOwnerWithNoCommit` of `TestBoardWrites_UnderTheSkipVariables`.
- **Push and replay**, `TestPushReplayFlow`, with merge rules in `TestFabricReplay`:
  - `TestBoard_SetStatusPushed`.
  - `TestBoard_DoneMarkLandsAfterEarlierWritesOnAMovedOrigin`: `AfterARunStatusWrite`,
    `AfterAWriteLeftBoardJSONUncommitted`.
  - `TestBoardWrites_UnderTheSkipVariables`: `SkipPushCommitsTheStatusOnly`.
  - `TestPush_BoardReplay`: `APrimeRecordsPushRejectedAfterThisMachinesFinalizeKeepsTheLandingsCommits`,
    `ABoardSyncReplayAndABoltPushDeferredByTheBoardLock`, `AParkedPushOfABranchGoneOnOriginDoesNotRecreateIt`,
    `AnUnreachableOriginRestoredDuringTheBackoffRecordsNothingAndPushes`, `PairPushesAgainstOriginsBoard`.
  - `TestBoltReplay_UnderAReplacedBoardReplayer`.
  - `TestBoltReplayByEntry`: `BoardPullsOfDifferentEntriesBothMachinesChanged`,
    `PullsOfCommitsThatAlsoChangeTheHeddleStore`, `EventRecordAppendsOfBothMachinesMergeByLine`,
    `AFailedApplyRestoresTheStartingTipAndKeepsTheSetAsideTag`,
    `ARejectedBoardPushReplaysOntoOriginInAOneRepositoryHub`.
- **Origin reconcile**, `TestOriginReconcileFlow`:
  - `TestEndedSetOnOrigin`: `AnEntryPrunedOnOriginIsEndedEvenAfterLocalBoltFastForwardedPastTheRemoval`,
    `AnEntryDoneAndThenPrunedOnOriginIsEnded`.
  - `TestReconcileOrigin_EndedRuns` and `TestReconcileOrigin_OwnedElsewhere`, every subtest unchanged.
- **Upsert**, `TestUpsertVerbs`: `TestUpsertTask`, `TestUpsertTaskNewTaskSequentialID`, `TestUpsertTaskDefaults`,
  `TestUpsertTaskPreservesFields`, `TestUpsertTaskGroupKeyError`, `TestUpsertTasksBatch`.
- **Promote**, `TestPromoteVerbs`: `TestPromote`, `TestPromoteMakesNoteATaskAndIsIdempotent`,
  `TestPromotePreservesRecipeAndLabels`.
- **Prune**, `TestPruneVerbs`: `TestPrune`, `TestPruneRemovesDoneEntryAndDesignDocKeepsAbandoned`,
  `TestPruneRemovesARaddleStoreOnceNoEntryItNamesIsLeft`.
- **Others**:
  - `TestRerender` is held by `TestHandles_AssignedOnLoad` and `TestRenderFailureAfterTheSaveKeepsTheWrite`.
  - `TestRemoveTaskMissing` is a subtest of `TestRemoveTaskStripsTheSlugFromDependsOn`.
  - `TestSetDeps` is held by `TestKindDependencyRules`.

### `internal/boardcli`

- **Intake**, `TestIntakeFlow`, with pure rules in `TestIntakeRules`:
  - `TestIntakeList_ExcludesPullRequestsRecordedAndClosedAcrossPages`: `Compact`, `Full`, `EmptyCompact`,
    `EmptyFull`, `ListFailure`, `CommentListFailure`, `BoardLoadFailure`, `RepositoryUnresolved`,
    `RepositoryUnresolvedImport`, `RepositoryUnresolvedClose`.
  - `TestIntakeImport_NewNoteCommentsAndCloses`, `TestIntakeImport_FlagsEvidenceGaps`,
    `TestIntakeImport_FoldIntoEntry`, `TestIntakeImport_RecordedIssueIsNoOp`,
    `TestIntakeImport_RefusedBeforeAnyWrite`.
  - `TestIntakeOutsiderIssue_StaysOffTheBoardUntilVetted`, `TestIntakeStart_FloodOfWaitingIssuesStartsNoAgent`.
  - `TestIntakeImport_UnclosedIssueReportsShortResultAndClosePayload`: `CloseFails` is now
    `FailedCloseReportsShortResultAndClosePayload`, `InsideATent` is
    `UnclosedImportReportsShortResultAndClosePayload`.
  - `TestIntakeClose`: `inside a tent` is now `TentedCloseTouchesNoGitHub`,
    `pull request` is held by `TestIntakeRules` `Close/PullRequest`, the other cases are one row each.
  - `TestIntakeClose_RecordedOpenIssue`, `TestIntakeList_FromTheStrandShowsOnlyItsListingOnceVerdictsAreRecorded`,
    `TestIntakeImport_FromTheStrand`.
- **`TestCLI` steps**, each under its holder:
  - `merge_numeric_upsert_slug_errors`: `TestMergeTasks`.
  - `merge_set_status_missing_target_errors`: `TestMergeTasksSetStatusRollback`.
  - `set_status_absent_status_key_errors`: the row `set_status_bare_handle_lacks_status`.
  - `set_status_missing_target_errors`: the missing-target case of `TestSetStatus`.
  - `set_deps_both_keys_errors`: the row `get_both_keys_errors`.
  - Promote refusals: `tier is an unknown key` by `unknown key`, `unknown slug` by `TestPromoteVerbs`,
    `unknown dependency` by the row `promote/store refuses a dangling dependency` of `TestPromoteVerbs`.
  - Queue `absent entry`: `TestMoveInQueue`. Rename `unknown source`: `TestRename_Refusals`.
- **Run settings, account and project settings subtests of `TestCLI`**:
  - `a key absent from the template`, `a shape mismatch`, `a closed key` and the moved-key subtest:
    `TestPrepareRunSettings`.
  - The task session's profile change and `promote --account` refusal, and the beam-orch rows `an entry outside the beam`,
    `a new entry under no project`, `a member moved out of the beam`, `the beam itself`, `another role in the beam`,
    `the orch of another beam`, `a nested beam's orch outside its beam`: `TestJudgeRunSettingsCaller`.
  - `a negative number`, `a word`, `a number above 26`: `TestCheckAccount` and the account-form table
    of `internal/beamsetting`.
  - `another module`, `the account`: `TestNewTask_PlainProjectRunSettings`.

### `internal/creelengine`

- `TestStore_Mail`:
  - `Inbox_OrchCallerSeesPlainCounts`: `Read_SetsAndInbox`.
  - `Post_ToOrchJournalsPostedOnly`: `TestStore_SupersedeReturnsTheSendersUnreadMailUnderTheSameTopic`.
  - `Reply_ToOrchJournalsPostedOnly`:
    `WaitReply_AReplyThatLandedWhileNoWaitWasRegisteredIsHandedOverWithoutADeliveredRecord`.
  - The `LineOverTheBudget` row of `PostInterrupt_RefusalsSendNoKeyAndStoreNothing`: `TestMailRules` `LineOverBudget`.
- `TestStore_InjectAndHold`: `Hold_OnOrchIsAProgramsAlone` is held by the `OrchHeldBy*` rows of `TestMailRules`.
- `TestScheduler_Injects`: `TextAndCommandInjectsAreTypedInQueueOrder` is held by
  `InjectCommand_AProgramsIsQueuedInOrderBehindATextInject` and `TestDeliveryAction` `Dispatch/InjectWithNoHold`.
- `TestScheduler_HookWake`:
  - `ARunningTurnRingsNothingUntilItEnds`: `TestDeliveryAction` `Wake/TurnInProgressRingsNothing`.
  - `ARingUnansweredForTheWindowIsFollowedByTheBell`: `Wake/UnansweredRingPastTheWindowBellsAtOnce`
    and `AReleasedRingClaimLeavesTheMailUnreadAndTheBellFollows`.
  - `APauseRingsNothing`: `APauseReadAtTheRingRingsNothingAndKeepsTheWaiter`.
  - `UnderAnotherSendersHoldOnlyTheOwnersMailMakesASet`:
    `AMarkedWaiterUnderAnotherSendersHoldIsRungWithTheOwnersMailOnly`.

### `internal/creelcli`

No rule moved here.
Steps of `TestCreelCLI` that can share one hub and daemon now do, and these subtests are gone:

- `log shows a stalled event with its receiver and reason`: `TestScheduler_Injects`
  `ChangingStallIsJournaledOncePerChangeAndStopsOnceTyped`.
- `log --id prints a carried entry's kind`: `TestDaemon_Lifecycle` `DayChangeRunsRetentionFromThePoll`,
  and the printed `kind` key by the `post --expect-reply` subtest of `TestCreelCLI`.
- `the reply probe reports a strand's unanswered question and no question of another strand`: `TestStore_AwaitsReply`.
- `hook-read on a Stop hands out one budgeted block per claim`: `TestStore_ClaimAtBoundary`
  and `TestHookVerbDecisions` `HookReadExit`.
- `hook-read after a tool call hands out whole lines up to the claim budget`: `TestStore_ClaimAtBoundary`
  `StopsAtTheBudgetButHandsOutAtLeastOne` and `BudgetCountsTheNewlinesJoiningTheLines`.
- `hook-wait with no daemon to reach`: `TestHookVerbDecisions` `HookWaitExit` `LinesNotWritten`.
- `a hook-wait superseded by a newer one`: `TestScheduler_HookWake` `ANewerWaiterOfTheStrandSupersedesTheOlder`
  and `HookWaitExit` `NothingWrittenAndNoError`.

### `internal/slackengine`

- **Relay**: `TestRelayRules` (`LockWait`, `FirstRead`, `ForwardedToEnsure`); the wake loop's exits keep
  their `TestRunRelay` rows.
- **Mention**: `TestOutboundRead` `KnockOffPostMentionsTheOperator` replaces
  `TestOutboundRead_KnockOffPostMentionsTheOperator`, whose window cases are held by `TestOperatorMentionsDue`.
- **Retry and wait**:
  - `TestInboundRead` `FailedReadStaysOwedAndIsMadeAgainOnceItStands/HintedServerError`: `TestRetryRules`
    `OwedAfterFailure/Transport`.
  - The past-retention message and envelope of two `TestBridgeReceive` subtests: `TestRetryRules`
    `PastMachineRetention`.
  - `TestOutboundRead` `EmptyPollThatWaitedOutTheFloorIsFollowedAtOnceByTheNext`
    and `EmptyPollsBackOffAndAPollThatWaitedItOutResetsTheWaitToTheFloor`: `TestLoopWait`.
- `TestInboundRead` `BodyOverCreelsCapIsAnsweredNotPosted/AtTheCap` is dropped, since it re-checked creel's own cap.

## To check by hand

- `internal/boardengine`'s tier1 git calls rose from 3259 to 3482 (with `boardtest`, from 3455 to 3482).
  The rise is not traced to single tests; confirm that it is acceptable.
- `TestBridgeReceive` no longer feeds a past-retention message or envelope, and asserts that the held cursor
  is unmoved instead of past it.
  Confirm that the `PastMachineRetention` rows of `TestRetryRules` are enough.

## Merge danger

**Door:** two-way
**Blast radius:** creel
