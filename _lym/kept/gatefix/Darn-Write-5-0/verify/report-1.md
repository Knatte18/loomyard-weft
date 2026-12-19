The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/dobby-pass-gate-remaining-calls/.lym/verify/verify-1.log

Log tail:

gate test: diff scope from 88e7148e827da2865cbe7f6128a80e00454554a8 for tier1
gate test: --gate darn-write has scope own, so it runs the changed packages alone, with each package whose tests name a changed embedded file's variable; a key of scope all runs the packages that depend on them
gate test: go vet compiles 118 packages (2 under cmd, 1 under contracts, 1 under docs, 112 under internal, 2 under tools), whose build or tests import the change's packages, with their tests
gate test: tier0 is covered by tier1 and not run separately
gate test: tier1 skips TestAgentFiledIssues_NoCreateIssueOutsideSelfreport, TestAgentMessaging_NoEngineTool, TestAnOwnUserRunnerTakesRunsOverThePeerLink, TestBareTemp_NoCreationInTheBareSystemTempDirectory, TestBrowserServer_OnlyTheHubViewStartsOne, TestCSharpFixtures_CompileWithDotnet, TestCheckedCallInvariant_RawSitesMarkedAndPinned, TestConfigStrictness_PinnedCallSiteSets, TestCrossCompileLinux, TestDaemonWakeups_UnboundedWaitsStayAboveTheFloor, TestFarmLeaseFlowsOnOneLiveFarm, TestFarmListenerLifeCycle, TestFarmRunOfADotnetFixtureGetsOnlyThePackagesItLacks, TestFarmRunOfAPythonFixtureReadsTheJUnitFileTheFarmReturns, TestFarmWorktreeFlowsOnOneLiveFarm, TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet, TestGHGuard_NoShellOutOutsideGithubclient, TestGateRedFirst_Dotnet, TestGateTest_DotnetFixture, TestGlyphConversionChokepoint_NoLocalConversion, TestHermeticGitEnv_GitSpawningPackagesHaveTestMain, TestInteractiveSpawn_NoHeadlessClaude, TestLLMTier_OnlyLLMFilesReachAnLLM, TestNetworkModule_EachConcernHasItsOwner, TestNoCgo_NoFileOfTheModuleImportsC, TestPeerLinkDecidesWhichRunsReachAFarm, TestPullRequestGuard_OnlyLandingAndTeardown, TestRegistration_AllModulesRegistered, TestRemovedVerbs_NamedNowhere, TestRunnerCopiesTheCrashReportOfACrashedDotnetRuntime, TestShuttleStop_RemoveStrandOnlyInAllowedPackages, TestSpawnObservability_ProductionSpawnsAreLogged, TestSpawnRole_NoInlineRoleLiteral, TestTestOnlyCode_EveryProductionFunctionIsReachableFromAMain, TestTierPurity_UntaggedTestsSpawnNothing, TestTierTags_OneTierPerTestFile, TestTmuxIsolation_EveryTestPackageRunsThroughTestmainMain, TestTolerantRecords_NoStrictJSONDecode, TestTreeSitterLink_OnlyAllowedTestBinariesLinkIt, TestVerifiedTree_NoOtherVerifyRunCaller, TestVerifiedTree_NoRetiredMarker, since their //lym:only markers do not name --gate "darn-write"
gate test: tier1 on the farm has no verdict: the farm could not run it: gate test: cannot build lym for the tier: /var/lib/lymfarm-toolchains/lymfarm-go/go1.26.8/bin/go build -C /srv/lf/aus0/tree ./cmd/lym: exit status 1
# github.com/Knatte18/loomyard/cmd/lym
cmd/lym/stencilseed.go:144:74: not enough arguments in call to fabricengine.NewBolt(boltDir).PullThenCommitWritten
	have ([]fabricengine.BoltWrite, *fabricengine.Mutations)
	want ("context".Context, []fabricengine.BoltWrite, *fabricengine.Mutations)
; way forward: fix the build, then re-run the same command
gate test: tier1 had no verdict on the farm; running it once more on this machine
{"error":"gate test: cannot build lym for the tier: go build -C /home/knatte/Code/loomyard-LYMHUB/dobby-pass-gate-remaining-calls ./cmd/lym: exit status 1\n# github.com/Knatte18/loomyard/cmd/lym\ncmd/lym/stencilseed.go:144:74: not enough arguments in call to fabricengine.NewBolt(boltDir).PullThenCommitWritten\n\thave ([]fabricengine.BoltWrite, *fabricengine.Mutations)\n\twant (\"context\".Context, []fabricengine.BoltWrite, *fabricengine.Mutations)\n; way forward: fix the build, then re-run the same command","ok":false}
