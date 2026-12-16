The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/stall-watch-fixes/.lym/verify/verify-1.log

Log tail:

tely
gate test: tier1 skips TestAgentFiledIssues_NoCreateIssueOutsideSelfreport, TestAgentMessaging_NoEngineTool, TestAnOwnUserRunnerTakesRunsOverThePeerLink, TestBareTemp_NoCreationInTheBareSystemTempDirectory, TestBrowserServer_OnlyTheHubViewStartsOne, TestCSharpFixtures_CompileWithDotnet, TestCheckedCallInvariant_RawSitesMarkedAndPinned, TestConfigStrictness_PinnedCallSiteSets, TestCrossCompileLinux, TestDaemonWakeups_UnboundedWaitsStayAboveTheFloor, TestFarmLeaseFlowsOnOneLiveFarm, TestFarmListenerLifeCycle, TestFarmRunOfADotnetFixtureGetsOnlyThePackagesItLacks, TestFarmRunOfADotnetFixtureUnderUmask077PassesItsTests, TestFarmRunOfAPythonFixtureReadsTheJUnitFileTheFarmReturns, TestFarmWorktreeFlowsOnOneLiveFarm, TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet, TestGHGuard_NoShellOutOutsideGithubclient, TestGateRedFirst_Dotnet, TestGateTest_DotnetFixture, TestGlyphConversionChokepoint_NoLocalConversion, TestHermeticGitEnv_GitSpawningPackagesHaveTestMain, TestInteractiveSpawn_NoHeadlessClaude, TestLLMTier_OnlyLLMFilesReachAnLLM, TestNoCgo_NoFileOfTheModuleImportsC, TestPeerLinkDecidesWhichRunsReachAFarm, TestPullRequestGuard_OnlyLandingAndTeardown, TestRegistration_AllModulesRegistered, TestRemovedVerbs_NamedNowhere, TestRunnerCopiesTheCrashReportOfACrashedDotnetRuntime, TestShuttleStop_RemoveStrandOnlyInAllowedPackages, TestSpawnObservability_ProductionSpawnsAreLogged, TestSpawnRole_NoInlineRoleLiteral, TestTestOnlyCode_EveryProductionFunctionIsReachableFromAMain, TestTierPurity_UntaggedTestsSpawnNothing, TestTierTags_OneTierPerTestFile, TestTmuxIsolation_EveryTestPackageRunsThroughTmuxkitMain, TestTolerantRecords_NoStrictJSONDecode, TestTreeSitterLink_OnlyAllowedTestBinariesLinkIt, TestVerifiedTree_NoOtherVerifyRunCaller, TestVerifiedTree_NoRetiredMarker, since their //lym:only markers do not name --gate "darn-write"
gate test: tier1 runs with env values that differ from this session's environment: GOFLAGS=-trimpath -p=16 -timeout=20m -parallel=12; a result of tier1 reflects the tier's values, not the session's; way forward: read the result under those values, or change tiers.tier1.env with "lym config gate" from the prime
# github.com/Knatte18/loomyard/internal/tendercli
# [github.com/Knatte18/loomyard/internal/tendercli]
vet: internal/tendercli/cli_test.go:373:43: not enough arguments in call to PausePair
	have (*lymcwd.Location, string)
	want (*lymcwd.Location, string, string)
gate test: tier1 builds with GOFLAGS="-trimpath -p=16 -timeout=20m -parallel=12", and -trimpath makes runtime.Caller report module-relative file paths; a test locates its repository from its working directory or go.mod, never from a runtime.Caller path alone
gate test: tier1 computed host farm:septim wait 0.7s discovered 0 passed 0 failed 0 skipped 0 wall 11.8s exit 1 log /home/knatte/Code/loomyard-LYMHUB/_bolt/.lym/gate/runs/20261216T195356Z-tier1-414239.log
gate test: started 0 test binaries in tier1
gate test: --stop-on-fail ended the call after tier1 failed, so vet tier0, guard tier0 did not run
gate test: --gate "darn-write" lints no comments, so this call checked none; check them with `lym loom lint-comments --base 9637292a37b657c719fbbcb11d23d4c9ec7cb0cf`
gate test: failure report, every failure of this call:
tier1 (exit 1) on the farm machine septim; repeat it there with --host farm, log /home/knatte/Code/loomyard-LYMHUB/_bolt/.lym/gate/runs/20261216T195356Z-tier1-414239.log:
  its output:
    # github.com/Knatte18/loomyard/internal/tendercli
    # [github.com/Knatte18/loomyard/internal/tendercli]
    vet: internal/tendercli/cli_test.go:373:43: not enough arguments in call to PausePair
    have (*lymcwd.Location, string)
    want (*lymcwd.Location, string, string)
gate test: the change touches contracts/orchrole/role-chases.md, docs/overview.md, docs/research/README.md, docs/research/stall-watch-holes.md, internal/beamcli/chasewait.go, internal/beamcli/cli.go, internal/beamcli/doc.go, internal/dobbyengine/chaseline.go, internal/dobbyengine/chasewait.go, inter...
gate test: failed runs: tier1 (exit 1); the exit code is tier1's
