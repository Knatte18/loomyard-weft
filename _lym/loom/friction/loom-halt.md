loom halted blocked at Darn-Write

```
The verify command's run got no verdict from the farm, for the farm's own state, so no test judged the code: gate test got no verdict from the farm: tier1 (not run). No change to the code mends it, so the run stops here; resuming it runs the gate again, and the farm has to take runs before that run, which `lym gate status` shows.

Full log: /home/knatte/Code/loomyard-LYMHUB/farm-explicit-start/.lym/verify/verify-1.log

Log tail:

gate test: tier5 skips TestAgentFiledIssues_NoCreateIssueOutsideSelfreport, TestAgentMessaging_NoEngineTool, TestBareTemp_NoCreationInTheBareSystemTempDirectory, TestBrowserServer_OnlyTheHubViewStartsOne, TestCSharpFixtures_CompileWithDotnet, TestCheckedCallInvariant_RawSitesMarkedAndPinned, TestConfigStrictness_PinnedCallSiteSets, TestCrossCompileLinux, TestDaemonWakeups_UnboundedWaitsStayAboveTheFloor, TestFarmLeaseFlowsOnOneLiveFarm, TestFarmListenerLifeCycle, TestFarmRunOfADotnetFixtureGetsOnlyThePackagesItLacks, TestFarmRunOfAPythonFixtureReadsTheJUnitFileTheFarmReturns, TestFarmRunRoute, TestFarmWorktreeFlowsOnOneLiveFarm, TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet, TestGHGuard_NoShellOutOutsideGithubclient, TestGateRedFirst_Dotnet, TestGateTest_DotnetFixture, TestGlyphConversionChokepoint_NoLocalConversion, TestHermeticGitEnv_GitSpawningPackagesHaveTestMain, TestInteractiveSpawn_NoHeadlessClaude, TestLLMTier_OnlyLLMFilesReachAnLLM, TestNetworkModule_EachConcernHasItsOwner, TestNoCgo_NoFileOfTheModuleImportsC, TestPeerLinkFlows, TestPullRequestGuard_OnlyLandingAndTeardown, TestRegistration_AllModulesRegistered, TestRemovedVerbs_NamedNowhere, TestShuttleStop_RemoveStrandOnlyInAllowedPackages, TestSpawnObservability_ProductionSpawnsAreLogged, TestSpawnRole_NoInlineRoleLiteral, TestTestOnlyCode_EveryProductionFunctionIsReachableFromAMain, TestTierPurity_UntaggedTestsSpawnNothing, TestTierTags_OneTierPerTestFile, TestTmuxIsolation_EveryTestPackageRunsThroughTestmainMain, TestTolerantRecords_NoStrictJSONDecode, TestTreeSitterLink_OnlyAllowedTestBinariesLinkIt, TestVerifiedTree_NoOtherVerifyRunCaller, TestVerifiedTree_NoRetiredMarker, since their //lym:only markers do not name --gate "darn-write"
{"error":"gate test: the call's host is farm, and no listed peer can take tier1: the peer septim: no farm is connected to the farm listener; way forward: wait until `lym gate status` shows that a listed peer takes runs, as once a release its cause waits for has reached it, then re-run the same command; when none comes to, the operator takes the step each peer's cause names on that peer, such as `lym peer join --farm-for`, its link with this machine or its own keep-off removal, from a shell outside any lym session","ok":false}
lym gate test: farm fault: tier1 (not run); the farm gave no verdict for the farm's own state, and no failed run judged the code; way forward: wait until `lym gate status` shows that the farm takes runs, then re-run the same command
; way forward: run "lym loom resume" in the task worktree, which re-spawns Darn-Write with a fresh verify budget
```

producer: Darn-Write
state: blocked
anomaly: escalation-to-human
history_entries: 6
trace_file: /home/knatte/Code/loomyard-LYMHUB/farm-explicit-start/.lym/logs/trace-20261225T163404Z-6781726a24ec3c2f-3542964.log

history:
- Preflight / done / 2026-12-25T16:34:01Z
- Record-Write / done / 2026-12-25T16:34:02Z
- Drift-Baseline / skipped / 2026-12-25T16:34:04Z
- Drift-Await / skipped / 2026-12-25T16:34:05Z
- Drift-Expect / skipped / 2026-12-25T16:34:06Z
- Darn-Write / stuck / 2026-12-25T16:41:06Z
