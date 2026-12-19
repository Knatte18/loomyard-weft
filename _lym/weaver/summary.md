# Plan: test-cut-reed

## Batches

- `01-reedengine-verb-family-call-tests`: done after 2 attempt(s)
  - Files changed outside its targets: none
  - Pattern departures: none
- `06-reedengine-tier2-rig`: done after 1 attempt(s)
  - Files changed outside its targets: `internal/reedengine/realtmux_helper_test.go`
  - Pattern departures: none
- `07-reedengine-strand-lifecycle-flow`: done after 1 attempt(s)
  - Files changed outside its targets: `internal/reedcli/smoke_lifecycle_windows_test.go`
  - Pattern departures: none
- `08-reedengine-windows-layout-flow`: done after 1 attempt(s)
  - Files changed outside its targets: `internal/reedengine/ownwindow_test.go`, `internal/reedengine/windowflow_integration_test.go`
  - Pattern departures: none
- `09-reedengine-attached-client-flow`: done after 1 attempt(s)
  - Files changed outside its targets: none
  - Pattern departures: none
- `10-reedengine-server-flow`: done after 2 attempt(s)
  - Files changed outside its targets: none
  - Pattern departures: none
- `14-reedcli-rig`: done after 1 attempt(s)
  - Files changed outside its targets: none
  - Pattern departures: none
- `15-reedcli-window-flow`: done after 1 attempt(s)
  - Files changed outside its targets: none
  - Pattern departures: none
- `16-reedcli-recovery-flow`: done after 1 attempt(s)
  - Files changed outside its targets: `docs/research/no-fake-other-modules/shuttle-reed.md`
  - Pattern departures: none
- `17-reedcli-cli-lifecycle-flow`: done after 1 attempt(s)
  - Files changed outside its targets: `internal/reedcli/cli_integration_test.go`, `internal/reedcli/smoke_test.go`
  - Pattern departures: none
- `18-reedcli-watchdog-flow`: done after 1 attempt(s)
  - Files changed outside its targets: none
  - Pattern departures: none

## Verify gate fixes

- Fixer 1 on rung 1, ending done, was given:

```
Weaver hands this failure to a verify fixer, which fixes it and commits; Weaver then runs the verify again.
Verify gate failed (evaluation 1; the session may be re-prompted 2 time(s)).
The verify command exited with code 1 and named no failing test.
Full log: /home/knatte/Code/loomyard-LYMHUB/test-cut-reed/.lym/verify/verify-14.log
Log tail:
gate test: diff scope from 215fa5d7bb3c40d0eec76610a05363b03fe1457d for tier1
gate test: tier0 is covered by tier1 and not run separately
gate test: tier1 skips TestBannedDeclarations_CliPackagesCallIntoCliwire, TestBoardGuard_NoRawGitImportOrShellOut, TestCSharpFixtures_CompileWithDotnet, TestCrossCompileLinux, TestCwdMutationGuard_NotVacuous, TestGitrepoBoundary_PinnedRunCallSites, TestHubGenericStencils_NameNoGoTiers, TestJobTexts_JobPhraseOnlyInItsOwner, TestJobTexts_NoNewRepeatedLine, TestMutationRecord_FabricengineProductionSource, TestNetworkModule_GoModKeepsItsBounds, TestNoDeniedRecovery_ScannedSurfaceHasNone, TestNoDestructiveBypass_FabricengineProductionSource, TestNoRawGitMutation_WebsterProductionSource, TestNoUncontainedWrite_FabricengineProductionSource, TestRemoteRefsLock_FabricengineFetchesWritingTrackingRefsGoThroughGitrepo, TestStencils_ClaudeTermsOnlyInClaudePlaces, TestStencils_EveryEngineBlockHasACopyPerEngine, TestStencils_NameGoValues, TestStencils_NoSkillLoadInstructions, TestStencils_NoUnboundedAskOperator, TestStencils_OpeningStencilsRenderEditDirective, TestStencils_OpeningStencilsRenderParentDirective, TestTwillStencils_HostNeutral, TestVerifiedTree_PlanVerifySitesCallVerify, TestWebsterRetiredSteps_ScannedSurfaceHasNone, since no changed file matches their //lym:watch patterns
gate test: tier1 skips TestAgentFiledIssues_NoCreateIssueOutsideSelfreport, TestAgentMessaging_NoEngineTool, TestAnOwnUserRunnerTakesRunsOverThePeerLink, TestBareTemp_NoCreationInTheBareSystemTempDirectory, TestBrowserServer_OnlyTheHubViewStartsOne, TestCSharpFixtures_CompileWithDotnet, TestCheckedCallInvariant_RawSitesMarkedAndPinned, TestConfigStrictness_PinnedCallSiteSets, TestCrossCompileLinux, TestDaemonWakeups_UnboundedWaitsStayAboveTheFloor, TestFarmLeaseFlowsOnOneLiveFarm, TestFarmListenerLifeCycle, TestFarmRunOfADotnetFixtureGetsOnlyThePackagesItLacks, TestFarmRunOfAPythonFixtureReadsTheJUnitFileTheFarmReturns, TestFarmWorktreeFlowsOnOneLiveFarm, TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet, TestGHGuard_NoShellOutOutsideGithubclient, TestGateRedFirst_Dotnet, TestGateTest_DotnetFixture, TestGlyphConversionChokepoint_NoLocalConversion, TestHermeticGitEnv_GitSpawningPackagesHaveTestMain, TestInteractiveSpawn_NoHeadlessClaude, TestLLMTier_OnlyLLMFilesReachAnLLM, TestNetworkModule_EachConcernHasItsOwner, TestNoCgo_NoFileOfTheModuleImportsC, TestPeerLinkDecidesWhichRunsReachAFarm, TestPollingAgainstControlMode, TestPullRequestGuard_OnlyLandingAndTeardown, TestRegistration_AllModulesRegistered, TestRemovedVerbs_NamedNowhere, TestShuttleStop_RemoveStrandOnlyInAllowedPackages, TestSpawnObservability_ProductionSpawnsAreLogged, TestSpawnRole_NoInlineRoleLiteral, TestTestOnlyCode_EveryProductionFunctionIsReachableFromAMain, TestTierPurity_UntaggedTestsSpawnNothing, TestTierTags_OneTierPerTestFile, TestTmuxIsolation_EveryTestPackageRunsThroughTestmainMain, TestTolerantRecords_NoStrictJSONDecode, TestTreeSitterLink_OnlyAllowedTestBinariesLinkIt, TestTypingLag, TestVerifiedTree_NoOtherVerifyRunCaller, TestVerifiedTree_NoRetiredMarker, since their //lym:only markers do not name --gate "webster"
{"error":"gate test: the call's host is farm, and no listed peer can take tier1: the peer septim: the farm on septim takes no run of this hub: the farm runs lym build 3c205b29df1f and this hub's is build eb04cb4e8217, and this machine holds no verified release; way forward: the hub's gate runs stay on this machine until the farm offers a release this machine installs, or until a newer signed release reaches the farm machine, or the operator's newer `lym` is installed there by a run of the peer setup script that `lym peer start` writes and prints on that machine, from a shell outside any lym session; the farm's offer installs its release here when this machine may take it; way forward: take the step each peer's cause names on that peer, such as `lym peer serve on`, its approval of this machine or its own keep-off removal, or connect a listed peer, which `lym gate status` shows","ok":false}
```

