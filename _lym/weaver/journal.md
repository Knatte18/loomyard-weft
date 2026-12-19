## Batch 01-core-leaf, attempt 1

The card gate fails a new top-level test or subtest of internal/webstercore on the count budget until
`lym gate baseline raise github.com/Knatte18/loomyard/internal/webstercore --reason <why>` states why.
This batch raised it for card 1's tests only; a later card that adds tests there should expect the same finding.
internal/webstercore/doc.go holds the package doc, to which each later card adds one paragraph naming its family;
`lym loom lint-comments` requires one sentence per line there.

Reads:
- `internal/webstercore/doc.go`: the core's package doc, where each family paragraph is added
- `internal/webstercore/wayforward.go`: WayForwardSteps, the renderer every core refusal's way forward goes through
- `internal/websterengine/reset.go` lines 87-122: noStartToMoveTo, the wayForwardSteps delegate and resetRefusal

## Batch 02-reset-rules, attempt 1

The reset rules are in internal/webstercore/reset.go; engine refusals are now *webstercore.ResetRefusal errors.
The CLI cut's reset-mode cards can extend that file; its target-name constants are unexported.
The raise of webstercore's count baseline covers TestResetRules only, so a later card adding a top-level test there raises it again.
`lym loom lint-comments` rejects a doc.go sentence broken before "and" when no independent clause follows.

Reads:
- `internal/websterengine/reset.go`: PlanReset and the wrappers that build facts for webstercore's reset rules
- `internal/webstercore/reset.go`: ResetRefusal, the reset facts types and their rules
- `internal/webstercore/reset_test.go`: TestResetRules, the tier0 rule table pattern

## Batch 03-merge-rules, attempt 1

The merge rules are in internal/webstercore/merge.go; gitwrap.go keeps every git read and asks the core what each one means.
The raise of webstercore's count baseline now states TestMergeRules, so a later card adding a top-level test there raises it again.
`lym gate test --tier 1 ./internal/websterengine` passed on the card 3 tree (1377 passed), beyond the tier0-only card gate.

Reads:
- `internal/webstercore/merge.go`: the merge facts types, JudgeParentMerge, StepParentWalk, the head refusal texts and FixCommitVerdict
- `internal/webstercore/merge_test.go`: TestMergeRules, the tier0 rule table of the merge family
- `internal/websterengine/gitwrap.go` lines 40-365: the engine's merge helpers that build facts for the core's merge rules

## Batch 04-audit-rules, attempt 1

Audit rules are in internal/webstercore/audit.go. The reason, note and step words it renders are exported there,
and the constants in websterengine/findingtext.go alias them, so edit the words in the core.
The card gate passed with TestAuditRules added and reported no count-budget finding;
`lym gate test --tier 1 ./internal/websterengine` also passed on the card 4 tree (1377 passed).
`lym loom lint-comments` rejects a doc comment sentence broken mid-clause across two lines.

Reads:
- `internal/webstercore/audit.go`: the audit evidence and verdict types, JudgeAuditAcceptance, ClassifyRecordsSide, StepAcceptHead, the restore steps and the shared reason, note and step constants
- `internal/webstercore/audit_test.go`: TestAuditRules, the tier0 rule table of the audit family
- `internal/websterengine/auditledger.go` lines 88-235: AcceptPendingAudit and reconcileAcceptHead, which gather facts for the core's audit rules

## Batch 05-verify-gate-rules, attempt 1

The verify gate's rules are in internal/webstercore/verifygate.go; the closure in websterengine/verifygate.go keeps every seam call and its order.
The raise of webstercore's count baseline now states TestVerifyGateRules, so a later card adding a top-level test there raises it again.
`lym gate test --tier 1 ./internal/websterengine` passed on the card 5 tree (1377 passed), beyond the tier0-only card gate.
`lym loom lint-comments` rejects a comment sentence broken before "and" or after a comma that opens no independent clause.

Reads:
- `internal/webstercore/verifygate.go`: the arrival, run, earlier pre-fix head and pass-record facts, their step functions, RouteFailure and FixedHeadOnPass
- `internal/webstercore/verifygate_test.go`: TestVerifyGateRules, the tier0 rule table of the verify gate family
- `internal/websterengine/verifygate.go` lines 314-420: setPreFixHead, earlierPreFixHead, recordGatePass and mutateGateState, the state helpers that build facts for the core

## Batch 06-record-outcome-rules, attempt 1

The record outcome rules are in internal/webstercore/recordbatch.go; websterengine's answerPostBatch builds the post-batch facts for both record-batch and recover-batch.
The raise of webstercore's count baseline now states TestRecordOutcomeRules, so a later card adding a top-level test there raises it again.
recoverbatch.go's ratchet entry in cmd/lym/filelength_test.go is now 1036.
The card gate skips that ratchet guard; `lym gate test --tier 0 ./cmd/lym -- -run '^(TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet)$'` passed.

Reads:
- `internal/webstercore/recordbatch.go`: JudgeSecretPaths, SecretCheckDue, PostBatchFacts and AnswerPostBatch
- `internal/webstercore/recordbatch_test.go`: TestRecordOutcomeRules, the rule table of the batch record family
- `internal/websterengine/recordbatch.go` lines 327-730: RecordBatch and failOnSecretPaths, with the core calls

## Batch 07-run-level-rules, attempt 1

The run level's rules are in internal/webstercore/runlevel.go; SettleDone is pure and finishMasterDone calls it again as the gate reason and the shell warnings become readable.
webstercore's doc.go gained the run level paragraph; this card's gate reported no count-budget finding.
runlevel.go's ratchet entry in cmd/lym/filelength_test.go is now 1458; the card gate skips that guard, and it passed when run by name in tier0.

Reads:
- `internal/webstercore/runlevel.go`: MasterEndFacts, DoneFacts, SettleDone, BatchDoneOffenders and ForkAuditShortfall
- `internal/webstercore/runlevel_test.go`: TestRunLevelRules, the tier0 rule table of the run level family
- `internal/websterengine/runlevel.go` lines 800-1025: Run's end-of-Master switch, finishMasterDone, mapMasterDone and verifyEveryBatchDone with their core calls

## Batch 08-classify-rebaseline-rules, attempt 1

Classification and begun-card rules are in internal/webstercore/classify.go; the CLI's reset choices are in internal/webstercore/clireset.go.
clireset.go adds ResetPushOutcome, the type of ResetSyncFacts.Push, which the plan did not name.
classify.go holds unexported copies of the finding class strings that websterengine/audit.go declares.
The card gates reported no count-budget finding for the two new tests.
A gate's cold fixer may edit a new comment for `lym loom lint-comments`, so re-read the file before editing it again.
`lym gate test --tier 1 ./internal/websterengine ./internal/webstercli` passed on the final tree (1660 passed, 6 skipped), beyond the card gates.

Reads:
- `internal/webstercore/classify.go`: StepClassifyViolation and JudgeBegunCard with their facts types
- `internal/webstercore/classify_test.go`: TestClassifyRebaselineRules, the tier0 table of both
- `internal/webstercore/clireset.go`: ChooseResetMode, TentedResetRefusal, PushesRecords and AnswerResetSync
- `internal/webstercore/clireset_test.go`: TestCLIResetRules, the tier0 table of the reset verb family
- `internal/webstercli/reset.go` lines 101-460: websterCLI.reset, resetTented and pushResetRecords with their core calls
- `internal/webstercli/reset_test.go` lines 268-330: TestResetCmd_SyncFailureAndTheRecordsPush, whose rules TestCLIResetRules holds

## Batch 10-cli-outcome-rules, attempt 1

The CLI outcome rules (records sync, recover-batch answer, validate scope, pause refusal) are in internal/webstercore/clioutcome.go.
BatchPauseRefusal returns "" until Covered is set, so refuseCovered claims Master only under a covering pause.
The card gate reported no count-budget finding for TestCLIOutcomeRules.
`lym gate test --tier 1 ./internal/webstercli` passed on the card 10 tree (274 passed, 6 skipped, the farm's one skip rerun here), beyond the card gate.

Reads:
- `internal/webstercore/clioutcome.go`: StepFabricSync, AnswerRecover, ChooseValidateScope and BatchPauseRefusal with their facts types
- `internal/webstercore/clioutcome_test.go`: TestCLIOutcomeRules, the tier0 table of the verb outcome family
- `internal/webstercli/recoverbatch.go` lines 248-450: recoverBatchCmd's re-check, spawn, await and persist phases with the answer switch
- `internal/webstercli/sync.go`: fabricSync, returning the commit's Committed beside its error
- `internal/webstercli/batchpause.go` lines 38-90: refuseCovered, which gathers PauseFacts

## Batch 11-engine-rig, attempt 2

websterengine is cut: 26262 test lines and 224 top-level tests before, about 18300 lines and 110 tests after;
the redundancy report reads `redundancy: internal/websterengine (109 tests)`. Its tier0 git_calls were 0.
The change description's deletion list and its Loosened-Check lines are in card 15's commit message.
`TestFailBatch_RecordsSuspectBlobs` was dropped without moving its absent-file and pane-cwd assertions, which are runplan.SuspectBlobs behaviour.
bracketflow's readOnlyEntry hand-writes the fabric-reference entry text; fakeGit and fakeIndex stay only under the standing fixtures.
The farm on septim runs another lym build than this hub, so gate runs ran on this machine; the batch gate passed there, with tier0 carried from the same tree.
`lym gate report` can take over two minutes, so give its Bash call a long timeout.

Reads:
- `internal/websterengine/broadrig_test.go`: webRig, the engine's shared rig, and its helpers
- `internal/websterengine/bracketflow_test.go`: TestBracketFlow: begin-batch, re-check and accept-audit steps
- `internal/websterengine/doc.go`: the Tests section naming the rig, the flows and the standing fixtures
- `docs/research/no-fake-other-modules/webster-shed.md` lines 18-60: stand-in rows of websterengine and the start of webstercli's
- `docs/research/README.md` lines 619-620: the stand-in inventory's index entry with its outcome line

## Batch 16-cli-rig, attempt 1

Card 17's new flow tripped the webstercli test-count budget, so this batch ran `lym gate baseline raise` for
internal/webstercli. The narrow tests it covers still exist until card 21 deletes them.
cliRig helpers added in bracketflow_test.go: state, save, recordsSubject, and requireKeys; reset and wiring flows use them.
oneCardPlan (bracketflow_test.go) and newVerifyRig/verifyOnRig (verify_integration_test.go) are shared rig helpers too.
resetflow_test.go defines originTip and seedResetRun; runCommand (wiringflow_test.go) runs Command() with its pre-run.
hostreset_test.go's hostReset* helpers and reset_test.go's squatCorrespondenceIndex now have rig replacements.
Standalone wiring refuses every verb until the default plan directory holds a plan.
cli_integration_test.go's comment saying status needs no plan is wrong; that test is one card 21 deletes.
The farm host lacks the Landlock ABI, so the host-run reset steps rerun on this machine.
Card 20 removed verifyGateConfig from the webster-shed.md stand-in row.

Reads:
- `internal/webstercli/broadrig_test.go`: cliRig, newCLIRig, newCLIRigAtSubpath, run, commit, seedRun, setConfig, failCorrespondenceRecord
- `internal/webstercli/bracketflow_test.go`: TestBracketVerbsFlow and the state, save, recordsSubject and requireKeys helpers
- `internal/webstercli/resetflow_test.go`: TestResetVerbFlow, holding the reset and host-run rules of reset_test.go and hostreset_test.go
- `internal/webstercli/wiringflow_test.go`: TestWiringFlow, holding the pre-run, sync and subpath rules
- `docs/research/no-fake-other-modules/webster-shed.md` lines 35-49: stand-in rows of webstercli

## Batch 21-cli-cut, attempt 1

After figures for the change description (before figures are in the plan overview).
Test lines and top-level tests other than TestMain: websterengine 26262/224 -> 18395/110; webstercli 8853/96 -> 6467/56; webstercore (new) 975/11.
Redundancy report after the cut (.scratch/test-redundancy-test-cut-webster.md, not committed):
`redundancy: internal/websterengine (110 tests)`, `redundancy: internal/webstercli (56 tests)`, `redundancy: internal/webstercore (11 tests)`.
Candidate lists: websterengine TestCheckParent_KeysDistinctAndStable, TestWebsterGeometryHelpers,
TestRebaseline_AfterRecordBatchBoundBegunCard_Regression330, TestRecoverBatch_AmendedCards;
webstercli TestCardFixerOn, TestWire_StandaloneMode (both kept for what they assert); webstercore TestWayForwardSteps.
tier0 git_calls, both 0: websterengine measured 2026-12-19T20:54:30, call 1797710062493431367-1606585, start 20:54:30;
webstercli measured 20:57:59, call 1797710083853556006-1614684, start 20:57:59.
tier1 git_calls: websterengine 1870 -> 1234 (849 passed, start 2026-12-19T20:58:29+01:00);
webstercli 2149 -> 2240 (198 passed, 6 skipped, start 2026-12-19T20:59:05+01:00); webstercore none, its tests being tier0.
The after runs ran on neve with --host local, not on septim: the farm refused this hub's lym build,
so unlike the webstercli before figure nothing was skipped on a farm and rerun locally.
No gate call reported a cost finding, so no baseline was raised.
Builder call caps: webstercli 79, websterengine 160.
Card 21 kept the host-run protections of the deleted host reset test as sub-steps of TestResetVerbFlow's host step.

Reads:
- `internal/webstercli/resetflow_test.go`: TestResetVerbFlow: the reset targets, owed push, partial reset, standalone keep and the host run's refusals
- `internal/webstercli/verbs_test.go`: verbsFixture, the standing-fake verb tests and TestBracketVerbs_FabricSyncFailureKeepsSavedState
- `internal/webstercli/doc.go`: the package doc, with the Tests section naming the rig, the flows and the core rows
