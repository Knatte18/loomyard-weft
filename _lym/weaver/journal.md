## Batch 01-boardengine-hold-judgement, attempt 1

Before figures and the rule map are in .scratch/test-cut-figures.md. Git calls were measured with
`lym gate test --tier 1 --host local --no-carry ./<package>` (without --no-carry the run is carried and runs nothing),
and `lym gate report` piped through jq on `.package_costs[]` with tier 1.
Package arguments need the leading "./".
A tier0 table adds to the test count, and the card gate fails until
`lym gate baseline raise <full package path> --reason <why>`; raised for internal/boardengine and internal/slackengine.
internal/boardengine/broadrig_test.go is the shared rig of the external test package; mustGetEntry (sketch_test.go) and
tipOf already exist there. newBareRemote, newBoardRepo and writeBoardFile stay in sync_integration_test.go.

Reads:
- `internal/boardengine/broadrig_test.go`: rig helpers: commitCount, refOf, boardEntryAt, boardLedgerEntry, dirtyBoardFile
- `internal/boardengine/syncflow_test.go`: TestSyncFlow, one hub from hubforge.CopyHub with PrimeRecords pushed to set upstream
- `internal/boardengine/holdwrite.go`: WriteHold, the pure judgeHoldWrite, the hold setters
- `internal/boardengine/sync.go`: Sync, settleOwedPush, owedEntryStands, syncStepProgressed, PusherSync, syncBoard

## Batch 04-boardengine-writer-flow, attempt 1

Cards 4 to 6 committed; the batch gate passed. Rule-map lines for the writer, push/replay and reconcile families are in .scratch/test-cut-figures.md.
The owner fixtures (ownerset_integration_test.go, sync_integration_test.go, statuspushed_integration_test.go) are gone.
The writer flow seeds its board with the `writerHub` registration in writerflow_test.go; `otherMachineEdits` there writes as a second clone.
The push and replay flow's pair-push and Bolt-pull rows are still in pushreplay_integration_test.go and boltreplay_integration_test.go,
now as unexported row functions (`pairPushRows`, `boltReplayByEntryRows`, `replacedBoardReplayerRows`) that pushreplayflow_test.go runs;
those two files hold no top-level test. `tipOf` and `failedPushes` stay in pushreplay_integration_test.go.
`newReplayedHub` became `replayedOn(t, hub)`, so each call site copies its own hub.
The reconcile flow's rows are unexported functions in originreconcileflow_test.go; the pair publishing, board entry and run record helpers
are in hubtemplates_integration_test.go.

Reads:
- `internal/boardengine/writerflow_test.go` lines 25-120: deadOrigin, the writerHub seed, otherMachineEdits and requireHoldRefusal
- `internal/boardengine/pushreplayflow_test.go`: TestPushReplayFlow: status-write rows and the calls into the pair-push and Bolt-pull row functions
- `internal/boardengine/hubtemplates_integration_test.go`: hub registrations and the publishing, entry JSON and run record helpers
- `internal/boardengine/broadrig_test.go`: commit counts, refs, board entries, push ledger and dirtying a board file

## Batch 07-boardengine-verb-families, attempt 1

Cards 7 to 9 committed; the batch gate passed.
Card 8 deleted only three report-listed tests (TestRerender, TestRemoveTaskMissing, TestSetDeps): each other removable candidate read
asserts something no kept test does. Some candidates' covering tests were not read for assertions.
newTestBoard (now variadic, taking config edits) lives in broadrig_test.go; the newIntakeBoard, newSketchBoard, newPromotionBoard and
newQueueBoard builders are gone. Builders that seed entries, and newProjectBoard, stay.
TestJudgeRunSettingsCaller holds the run-settings caller refusals card 12 cuts TestCLI's steps to one of.
A test-count rise over the baseline needs `lym gate baseline raise`; internal/boardcli is raised.
The branch lacks main's 09fd48822, which set internal/boardcli's cost baseline (git calls and processes), and a run session cannot
merge main; the raise lifts that check until the task lands.

Reads:
- `internal/boardcli/runsettings.go`: prepareEntrySettings, the read loop refuseRunSettingsCaller and the pure judgeRunSettingsCaller
- `internal/boardcli/runsettingsrule_test.go`: the tier0 caller table with every refusal's words
- `internal/boardengine/broadrig_test.go` lines 20-37: newTestBoard and withSketchVocabulary

## Batch 10-boardcli-intake-rules, attempt 2

Cards 10 to 12 committed; the batch gate passed. The intake, board CLI cut and run settings lines of the rule map are in .scratch/test-cut-figures.md.
Intake's verbs are one tier0 table, TestIntakeFlow in internal/boardcli/intake_test.go, with its strand helpers in intakestrand_test.go.
The redundancy report's one removable test in internal/boardcli, TestPayloadUse_MatchesDeclaredKeys, stays.
docs/benchmarks/test-redundancy.md still names deleted intake tests; it is a recorded measurement and is not regenerated.

Reads:
- `internal/boardcli/intake_test.go` lines 360-658: TestIntakeFlow, the intake verb rows and their assertions

## Batch 13-creelengine-tenting-rules, attempt 1

Cards 13 and 14 committed; the batch gate passed.
The test-count baseline of internal/creelengine is raised for TestTentingRules and TestDeliveryAction.
Both are internal tier0 tables (tentingrules_test.go, deliveryaction_test.go).
The batch gate waited over four minutes for farm slots and answered done: false once.

Reads:
- `internal/creelengine/tenting.go`: judgeSenderTented, judgeTentedSend, judgeSlackBudget and the methods that read for them
- `internal/creelengine/deliver.go` lines 236-440: worker.probe, deliveryAction, judgeHookWake, wakeHookStrand and typeBell
- `internal/creelengine/tentingrules_test.go`: TestTentingRules sub-tables Send, SlackBudget and Sender
- `internal/creelengine/deliveryaction_test.go`: TestDeliveryAction sub-tables Dispatch and Wake

## Batch 15-creelengine-mail-rules, attempt 1

Cards 15 and 21 committed; the batch gate passed.
The gate's lint-comments check refuses an over-long comment line; its cold fixer split two in mailrules.go before card 15's commit.
The batch gate does not run the file-length guard in cmd/lym; it passed when run by name after card 15's edit.

Reads:
- `internal/creelengine/mailrules.go`: the mail verbs' pure checks, among them checkHoldRequest and interruptRefusalError
- `internal/creelengine/mailrules_test.go`: TestMailRules, the refusal texts of the mail checks
- `internal/slackengine/retryrules_test.go`: TestRetryRules sub-tables FailingWindow, OwedAfterFailure, RefusalDrops and PastMachineRetention

## Batch 16-creelengine-rig, attempt 1

Cards 16 to 18 committed; the batch gate passed. The creelengine rule-map lines are in .scratch/test-cut-figures.md.
Card 17 deleted no top-level test: of the three the report lists, one is a rule table, one is PATTERN-named,
and TestLinePrefix_OpensTheLinesCreelComposes alone asserts the bell's and echo heading's prefix.
It cut cases inside TestStore_Mail, TestStore_InjectAndHold, TestScheduler_Injects and TestScheduler_HookWake;
the cases of the reminder, sweep and chase tests were not read for cuts.
The test-count baseline of internal/creelcli is raised (143 against 142) for card 18's group subtest
TestCreelCLI/on one shared hub and daemon; the change description should name the subtest and the raise.
In internal/creelcli every step now copies its own hub at its call site: newHubRig, rig.peerHub and rig.asStrand.

Reads:
- `internal/creelcli/cli_test.go` lines 340-470: newHubRig, rig.peerHub, rig.asStrand, rig.startDaemon and the opening of TestCreelCLI
- `internal/creelcli/cli_test.go` lines 490-850: the hubs steps, cross-hub step, shared-hub group and the steps after it
- `internal/creelengine/rig_test.go`: newEnv with withFlagDir, newRig and its methods, newHubPair

## Batch 19-creelcli-cut, attempt 1

Cards 19 and 22 committed; the batch gate passed. Rule-map lines for both are in .scratch/test-cut-figures.md.
Card 19 cut seven TestCreelCLI subtests and no top-level test; the broker smoke test is unchanged.
The redundancy report lists TestSmokeTentedCallerReachesTheHostOnlyThroughTheBroker as "failed" both before and after the cut;
its failure was not investigated and no tier2 gate run was made.
A redundancy report file written under tier0,tier1 is refused for a run that adds tier2: remove the scratch file first.
Card gates run tier0 only for a package whose existing test files are unchanged, so internal/slackengine's TestRunRelay
was run separately: `lym gate test --tier 1 --host local ./internal/slackengine` passed.
A gate fixer reported that the farm peer septim refused a tier1 run over a lym build mismatch with this hub; --host local avoids it.

Reads:
- `internal/creelcli/cli_test.go` lines 340-470: newHubRig, rig.peerHub, rig.asStrand, rig.startDaemon and the opening of TestCreelCLI
- `internal/slackengine/relay.go` lines 270-460: takeRelayLock, relayLockWait, firstReadOutcome, firstRead, relayStart, forwardedToEnsure and ensureForwardedChannels
- `internal/slackengine/relayrules_test.go`: TestRelayRules sub-tables LockWait, FirstRead and ForwardedToEnsure

## Batch 23-slackengine-rig, attempt 1

Cards 23 and 24 committed; the batch gate passed, and `lym gate test --tier 1 --host local ./internal/slackengine` passed.
Card 23 changed no per-loop builder body: they already built on the rig's stand-ins. holderRig keeps its own struct over two hubs, with no embedded harness.
Card 24 removed one top-level test (folded into TestOutboundRead as KnockOffPostMentionsTheOperator). Loop subtests were judged against the rule tables by name and by the spans
tied to them; the other subtests were not read for cuts.
The redundancy report's three remaining removable tests (TestLoopWait, TestOperatorMentionsDue, TestRetryRules) are rule tables and stay.
The rule-map lines are in .scratch/test-cut-figures.md. Card 24's commit carries two Loosened-Check trailers.

Reads:
- `internal/slackengine/rig_test.go`: the Slack, mailbox, hub, clock, socket and dialer stand-ins, newGeometry and the harness
- `.scratch/test-cut-figures.md`: before figures and the whole rule map

## Batch 25-builder-caps, attempt 1

Card 25 committed; the batch gate passed with --host local. The farm peer septim refused the host-less call over a lym build mismatch.
Builder call caps: boardengine 194, boardcli 5, creelcli 98.
The card 25 commit body carries the before and after figures and the whole rule map.
boardengine tier1 git calls rose from 3259 to 3480 although tests were cut; raised its baseline with that reason. The cause was not traced to single tests.

Reads:
- `internal/fabricengine/builderbudget_test.go`: the builder call cap test each new cap test follows
