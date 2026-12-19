# Card 15 — farm-cut

**Edit:**
- `lymnet/farmserve#`
- `lymnet/farmserve_test#TestStartProbes`
- `lymnet/farmserve_test#TestProbeSelfCheckThatFailsExitsFive`
- `lymnet/farmserve_test#TestProbeReadersMatchThisHostsTables`
- `lymnet/farmserve_test#TestARevokedKeysHeldForwardKeepsItsPortsParked`
- `lymnet/farmserve_test#TestRunnerMode`

**After:**
- `7-farm-rig`
- `8-farm-update-rules`
- `9-farm-provision-rule`
- `10-farm-root-rules`
- `11-farm-exit-codes`
- `12-farm-serve-flow`
- `13-farm-run-session-flow`
- `14-farm-cited-tests`

**Intent:**
Cut `lymnet/farmserve`'s narrow tests, one card for the package, by D5's criteria (the arbiter's recorded deletion decision, point 2).

1. Run no redundancy command: `lymnet/go.mod` makes `lymnet` its own module, which holds no `cmd/testtiming`, so `-pkg` cannot resolve the package from the repository root.
   The card deletes by D5's criteria, and the change description's `lymnet/farmserve` list records each deleted test.
2. Delete a test when a kept row or flow asserts the same outcome over a case that reaches the same branch:
   `TestRun`, the serve flow card 12 widened, for the uncited callers of `serve_test.go`, `connection_test.go` and `update_test.go`, such as `TestAdmitNamesTheShareOrTheCauseAndWayForward`, `TestALeaseThatWaitedIsAnsweredByThePolicyAsItThenReads`, `TestASecondCallerAskingForAnUpdateWhileOneIsPendingIsRefusedAndClosedOnceItEnds` and `TestACallerWhoseUpdateTheFarmCannotReceiveIsClosedWhenTheRetrySpanPasses`;
   `TestBeginRefusesWhileTheFarmDrains`, `TestACallerOfAnotherBuildIsGrantedNoRun`, `TestBeginProvisionRefusesWhatItCannotMeet`, `TestScheduler` and `TestModeExitCodes` for the decision cases cards 8 to 11 moved.
   Delete too a test or assertion that re-checks `lymnet/farmcore`'s admission or another lower package's answer, pins static wording, or exists for one past finding with no kept break.
   Otherwise its case becomes a row of the kept test of its rule.
3. Keep under their names (D5): every test a `pattern/` background cites — `TestRunnerMode`, `TestRunnerNamespacesAndMounts`, `TestServerLogsToItsRAMRoot`, `TestOwnUserServerConfinesAPeersRun`, `TestOwnUserModeRefusesAMachineThatLacksItsNeeds`, `TestFarmEntryServesItsCommandWordsAlone`, `TestAPeersLoginIsHeldToItsForcedCommandAndPorts`, `TestALinksPairingIsTakenOnlyFromItsOwnPeerAndHub`, `TestFarmReleaseRecords`, `TestACallerOfAnotherBuildIsGrantedNoRun`, `TestAFarmUserServerTakesOnlyAVerifiedNewerSharedRelease` — each trimmed to the rule its background cites, those card 14 trimmed being done;
   the `tier3` contract test `TestContract_TheRealSystemctlAnswersAsRecorded` (`units_contract_test.go`); the root row of `TestProbeMachine`;
   `TestBeginRefusesWhileTheFarmDrains`, the begin rule's table since card 8, and `TestRun`, the serve flow; `pattern/PATTERN-run-fsm.md`'s `TestRun` is `internal/runpusher`'s (D5), so the name binds nothing here.
4. The sshd, namespace, own-user, RAM root, tree store, npm lock, handoff and shared-release tests stay through the real mode (D4).
   Each uncited one (`TestHandoff`, `TestServerReusesItsRAMRoot`, `TestServerTrimsItsCachesBeforeAGrantOverTheirBound`, `TestServerAnswersBusyWhenATrimLeavesItShortOfFreeSpace`, `TestNPMLockInstallsOfflineFromTheRunsOwnCache`, the two tree-store tests, `TestARevokedKeysHeldForwardKeepsItsPortsParked`, `TestProvisionSendsTheCallersGoAndTheNextRunUsesIt`, the probe integration tests) is trimmed to one case of its substrate effect;
   the decision cases they hold become rows of cards 8 to 11's tables, and `TestHandoff` and `TestProbeSelfCheckThatFailsExitsFive` keep one exit-code row each as wiring.
5. Delete every helper, export-for-test (`export_test.go`, `export_linux_test.go`) and fixture nothing reads after the cut (D5).
6. Update text that names a test, file or helper the cut removes or merges (D8): `listenersocket_integration_linux_test.go` and `TestSocketWithAFarm` wherever a comment names them.
   `cmd/lym/networkmodule_test.go` names `lymnet/farmserve/a_test.go` only as a synthetic fixture path, which stays.
   No background names a removed test, since step 3 keeps every cited one, so no `pattern/*.md` edit is expected.

Of the external package `farmserve_test`, this card changes only the tests its **Edit:** group names; no other external-side test is cut.

The package ends with fewer test lines and fewer top-level tests than its before figures in the overview, counting the test card 11 adds.

Line budget (D1): cards 7 to 14 are estimated to add a net 380 lines, mostly the rule rows and the serve flow.
This card removes at least 500.
On the unchanged tree the four uncited callers step 2 names hold 174 lines.
The other uncited callers of `serve_test.go`, `connection_test.go` and `update_test.go` that step 2 judges hold about 340, and the trims of the substrate tests of step 4 add to both.
Kept by name: the tests of step 3 and `TestScheduler`.
When the deletions D5 allows do not reach the before figure, the card reports the measured lines and deletes no kept test.

**ImpactSummary:** Test-only across `lymnet/farmserve`'s `_test.go` files of both package sides, plus comment wording; production code and the cited tests' names are untouched.
