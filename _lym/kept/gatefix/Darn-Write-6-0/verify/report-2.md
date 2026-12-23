The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/heddle-launch-la-followup-a3d1c9/.lym/verify/verify-11.log

Log tail:

gate test: diff scope from 528af50ab061302fc19feaf5e7e885498db436dd for tier1, tier5
gate test: --gate darn-write has scope own, so it runs the changed packages alone, with each package whose tests name a changed embedded file's variable; a key of scope all runs the packages that depend on them
gate test: go vet compiles 281 packages (2 under cmd, 2 under contracts, 3 under docs, 261 under internal, 13 under tools), whose build or tests import the change's packages, with their tests
gate test: --gate darn-write runs no test of tier5, since the change touches no file gate.tiers.<tier>.watch_paths matches
gate test: tier0 is covered by tier1 and not run separately
gate test: tier1 skips TestAgentFiledIssues_NoCreateIssueOutsideSelfreport, TestAgentMessaging_NoEngineTool, TestBareTemp_NoCreationInTheBareSystemTempDirectory, TestBrowserServer_OnlyTheHubViewStartsOne, TestCSharpFixtures_CompileWithDotnet, TestCheckedCallInvariant_RawSitesMarkedAndPinned, TestConfigStrictness_PinnedCallSiteSets, TestCrossCompileLinux, TestDaemonWakeups_UnboundedWaitsStayAboveTheFloor, TestFarmLeaseFlowsOnOneLiveFarm, TestFarmListenerLifeCycle, TestFarmRunOfADotnetFixtureGetsOnlyThePackagesItLacks, TestFarmRunOfAPythonFixtureReadsTheJUnitFileTheFarmReturns, TestFarmWorktreeFlowsOnOneLiveFarm, TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet, TestGHGuard_NoShellOutOutsideGithubclient, TestGateRedFirst_Dotnet, TestGateTest_DotnetFixture, TestGlyphConversionChokepoint_NoLocalConversion, TestHermeticGitEnv_GitSpawningPackagesHaveTestMain, TestInteractiveSpawn_NoHeadlessClaude, TestLLMTier_OnlyLLMFilesReachAnLLM, TestNetworkModule_EachConcernHasItsOwner, TestNoCgo_NoFileOfTheModuleImportsC, TestPeerLinkFlows, TestPullRequestGuard_OnlyLandingAndTeardown, TestRegistration_AllModulesRegistered, TestRemovedVerbs_NamedNowhere, TestShuttleStop_RemoveStrandOnlyInAllowedPackages, TestSpawnObservability_ProductionSpawnsAreLogged, TestSpawnRole_NoInlineRoleLiteral, TestTestOnlyCode_EveryProductionFunctionIsReachableFromAMain, TestTierPurity_UntaggedTestsSpawnNothing, TestTierTags_OneTierPerTestFile, TestTmuxIsolation_EveryTestPackageRunsThroughTestmainMain, TestTolerantRecords_NoStrictJSONDecode, TestTreeSitterLink_OnlyAllowedTestBinariesLinkIt, TestVerifiedTree_NoOtherVerifyRunCaller, TestVerifiedTree_NoRetiredMarker, since their //lym:only markers do not name --gate "darn-write"
gate test: tier1 is carried, so it ran no test: it reuses the earlier pass of this tree, run /home/knatte/Code/loomyard-LYMHUB/_bolt/.lym/gate/runs/20261220T104805Z-tier1-2860042.log; way forward: to run its tests again, re-run the same command with --no-carry
gate test: tier1 computed carried wait 0.0s discovered 0 passed 0 failed 0 skipped 0 wall 0.0s exit 0 log /home/knatte/Code/loomyard-LYMHUB/_bolt/.lym/gate/runs/20261220T110843Z-tier1-3169869.log
gate test: started 0 test binaries in tier1
gate test: the scope is empty, so tier5 runs no command
gate test: tier5 computed host local wait 0.0s discovered 0 passed 0 failed 0 skipped 0 wall 0.0s exit 0 log /home/knatte/Code/loomyard-LYMHUB/_bolt/.lym/gate/runs/20261220T110844Z-tier5-3169869.log
gate test: started 0 test binaries in tier5
gate test: tier0 waits for a listed peer that can take it: a start of the farm's server over SSH began at 2026-12-20T12:08:43+01:00, and no farm has dialled since: a farm is expected to dial the listener soon
{"error":"gate test: the call's host is farm, and no listed peer can take tier0: the peer septim: no farm is connected to the farm listener; way forward: take the step each peer's cause names on that peer, such as `lym peer serve on`, its approval of this machine or its own keep-off removal, or connect a listed peer, which `lym gate status` shows","ok":false}
