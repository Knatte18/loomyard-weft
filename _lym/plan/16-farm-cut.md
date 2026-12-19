# Card 16 — farm-cut

**Edit:**
- `lymnet/farmserve#`

**After:**
- `8-farm-rig`
- `9-farm-update-rules`
- `10-farm-provision-rule`
- `11-farm-root-rules`
- `12-farm-exit-codes`
- `13-farm-serve-flow`
- `14-farm-run-session-flow`
- `15-farm-cited-tests`

**Intent:**
Cut `lymnet/farmserve`'s narrow tests, one card for the package, by D5's criteria (the arbiter's recorded deletion decision, point 2).

1. Run no redundancy command: `lymnet/go.mod` makes `lymnet` its own module, which holds no `cmd/testtiming`, so `-pkg` cannot resolve the package from the repository root.
   The card deletes by D5's criteria, and the change description's `lymnet/farmserve` list records each deleted test.
2. Delete a test when a kept row or flow asserts the same outcome over a case that reaches the same branch:
   `TestRun`, the serve flow card 13 widened, for the uncited callers of `serve_test.go`, `connection_test.go` and `update_test.go`, such as `TestAdmitNamesTheShareOrTheCauseAndWayForward`, `TestALeaseThatWaitedIsAnsweredByThePolicyAsItThenReads`, `TestASecondCallerAskingForAnUpdateWhileOneIsPendingIsRefusedAndClosedOnceItEnds` and `TestACallerWhoseUpdateTheFarmCannotReceiveIsClosedWhenTheRetrySpanPasses`;
   `TestBeginRefusesWhileTheFarmDrains`, `TestACallerOfAnotherBuildIsGrantedNoRun`, `TestBeginProvisionRefusesWhatItCannotMeet`, `TestScheduler` and `TestModeExitCodes` for the decision cases cards 9 to 12 moved.
   Delete too a test or assertion that re-checks `lymnet/farmcore`'s admission or another lower package's answer, pins static wording, or exists for one past finding with no kept break.
   Otherwise its case becomes a row of the kept test of its rule.
3. Keep under their names (D5): every test a `pattern/` background cites — `TestRunnerMode`, `TestRunnerNamespacesAndMounts`, `TestServerLogsToItsRAMRoot`, `TestOwnUserServerConfinesAPeersRun`, `TestOwnUserModeRefusesAMachineThatLacksItsNeeds`, `TestFarmEntryServesItsCommandWordsAlone`, `TestAPeersLoginIsHeldToItsForcedCommandAndPorts`, `TestALinksPairingIsTakenOnlyFromItsOwnPeerAndHub`, `TestFarmReleaseRecords`, `TestACallerOfAnotherBuildIsGrantedNoRun`, `TestAFarmUserServerTakesOnlyAVerifiedNewerSharedRelease` — each trimmed to the rule its background cites;
   the `tier3` contract test `TestContract_TheRealSystemctlAnswersAsRecorded` (`units_contract_test.go`); the root row of `TestProbeMachine`;
   `TestBeginRefusesWhileTheFarmDrains`, the begin rule's table since card 9, and `TestRun`, the serve flow; `pattern/PATTERN-run-fsm.md`'s `TestRun` is `internal/runpusher`'s (D5), so the name binds nothing here.
4. The sshd, namespace, own-user, RAM root, tree store, npm lock, handoff and shared-release tests stay through the real mode (D4).
   Each uncited one (`TestHandoff`, `TestServerReusesItsRAMRoot`, `TestServerTrimsItsCachesBeforeAGrantOverTheirBound`, `TestServerAnswersBusyWhenATrimLeavesItShortOfFreeSpace`, `TestNPMLockInstallsOfflineFromTheRunsOwnCache`, the two tree-store tests, `TestARevokedKeysHeldForwardKeepsItsPortsParked`, `TestProvisionSendsTheCallersGoAndTheNextRunUsesIt`, the probe integration tests) is trimmed to one case of its substrate effect;
   the decision cases they hold become rows of cards 9 to 12's tables, and `TestHandoff` and `TestProbeSelfCheckThatFailsExitsFive` keep one exit-code row each as wiring.
5. Delete every helper, export-for-test (`export_test.go`, `export_linux_test.go`) and fixture nothing reads after the cut (D5).
6. Update text that names a test, file or helper the cut removes or merges (D8): `listenersocket_integration_linux_test.go` and `TestSocketWithAFarm` wherever a comment names them.
   `cmd/lym/networkmodule_test.go` names `lymnet/farmserve/a_test.go` only as a synthetic fixture path, which stays.
   No background names a removed test, since step 3 keeps every cited one, so no `pattern/*.md` edit is expected.

The package ends with fewer test lines and fewer top-level tests than its before figures in the overview, counting the test card 12 adds.

**ImpactSummary:** Test-only across `lymnet/farmserve`'s `_test.go` files of both package sides, plus comment wording; production code and the cited tests' names are untouched.
