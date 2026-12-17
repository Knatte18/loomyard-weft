# Card 15 — tests-onto-the-starter

**Create:**
- `internal/farmserve/starthost_test.go`

**Rename:**
- `internal/farmlisten/server_linux_test.go` -> `internal/farmserve/listenerdial_linux_test.go`
- `internal/farmlisten/socket_integration_linux_test.go` -> `internal/farmserve/listenersocket_integration_linux_test.go`

**Edit:**
- `internal/farmserve_test#TestMain`
- `internal/farmserve_test#TestRunnerMode`
- `internal/farmserve_test#TestStartProbes`
- `internal/farmserve_test#TestProbeSelfCheckThatFailsExitsFive`
- `internal/farmserve_test#TestServerReusesItsRAMRoot`
- `internal/farmserve_test#TestServerLogsToItsRAMRoot`
- `internal/farmserve_test#TestServerTrimsItsCachesBeforeAGrantOverTheirBound`
- `internal/farmserve_test#TestServerAnswersBusyWhenATrimLeavesItShortOfFreeSpace`
- `internal/farmserve#runEntryWithStdin`
- `internal/farmserve#TestFarmEntryServesItsCommandWordsAlone`
- `internal/farmserve#startSecond`
- `internal/farmserve#TestHandoff`
- `internal/farmserve#TestRunnerNamespacesAndMounts`
- `internal/farmserve#ownUserMachine.start`
- `internal/farmserve#TestOwnUserServerConfinesAPeersRun`
- `internal/farmserve#TestOwnUserModeRefusesAMachineThatLacksItsNeeds`
- `internal/farmserve#unprivileged`
- `internal/farmserve#TestProvisionSendsTheCallersGoAndTheNextRunUsesIt`
- `internal/farmserve#TestRunSession`
- `internal/farmserve#connectedServer`

**Uses:**
- `plan:internal/testkit/farmkit#AskLease`
- `plan:internal/testkit/farmkit#OutcomeOf`
- `plan:internal/testkit/farmkit#RefusalReason`
- `plan:lymnet/testkit/farmstart#Install`
- `plan:lymnet/testkit/farmstart#StartFarm`
- `plan:lymnet/testkit/farmstart#StartUnprivilegedFarm`
- `plan:lymnet/testkit/farmstart#Run`
- `plan:lymnet/testkit/farmstart#ServeRole`
- `plan:lymnet/testkit/farmstart#Jobs`
- `plan:internal/farmserve#RunMode`
- `plan:internal/farmserve#ModeArgs`
- `plan:internal/farmserve#Host`

**After:**
- `11-farm-starter`
- `12-farm-server-seams`
- `13-farm-modes`
- `14-live-farm-tests`

**Intent:** Run the farm's tier1 tests through the stand-ins, in place and ahead of the move, with what they assert unchanged.

- `TestMain` calls `farmstart.ServeRole` first, with a function that takes `farmserve.ModeArgs` of the arguments and runs `farmserve.RunMode` under a test host.
  `starthost_test.go`, untagged support of the external test package, builds that host:
  `farmstart.Jobs`, `netkit.ShippedFarmLanguages()`, the floors `2.43.0` and `3.4`, the binary's own path, a fixed machine name,
  peer directories under the state directory the environment names, and a temp directory below `TMPDIR`.
  The entry point is one for the package's in-package and external tests, since both link into one binary.
- Every `lymbin.Build` with `lymbin.InstallFarm` becomes `farmstart.Install`, and each start and `RunWithEnvSplit` the starter's function.
  A test that ran the built `lym` from its build path runs the installed copy.
- The two test files that drive a real server through the listener move beside the server, as `listenerdial_linux_test.go` and `listenersocket_integration_linux_test.go`, both tier1.
  The network layer's tests then start no farm server.
  They take `farmkit`'s lease ask and outcome wait, and judge a refusal through `farmkit.RefusalReason`.
- `listenersocket_integration_linux_test.go` writes its worktree's tar with `archive/tar` from the two files it makes, in place of `gitrepo.WriteWorktreeTar`, and takes the machine name of the test host.
- It and `TestRunnerMode` ask for the JUnit format as `farmwire.ResultsJUnit`, in place of `langtable`'s.
- `TestServerLogsToItsRAMRoot` keeps both lines it wants in the log file: the server's, and the runner's `spawning tier command`, which `farmstart.Jobs` logs too.

The contract of `farmstart.Jobs` with lym's own implementation is the test of card 12.
A request these tests send turns neither guard on and asks for no prebuild, so the stand-in refuses none of them.

**ImpactSummary:** Test code alone; the farm's tests stop building `lym` and start copies of their own binary.
