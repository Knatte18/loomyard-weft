# Plan: test-cut-webster

## Batches

- `01-core-leaf`: done after 1 attempt(s)
  - Files changed outside its targets: none
  - Pattern departures: none
- `02-reset-rules`: done after 1 attempt(s)
  - Files changed outside its targets: `internal/websterengine/reset.go`
  - Pattern departures: none
- `03-merge-rules`: done after 1 attempt(s)
  - Files changed outside its targets: `internal/websterengine/gitwrap.go`
  - Pattern departures: none
- `04-audit-rules`: done after 1 attempt(s)
  - Files changed outside its targets: `internal/websterengine/findingtext.go`
  - Pattern departures: none
- `05-verify-gate-rules`: done after 1 attempt(s)
  - Files changed outside its targets: none
  - Pattern departures: none
- `06-record-outcome-rules`: done after 1 attempt(s)
  - Files changed outside its targets: `internal/websterengine/recordbatch.go`
  - Pattern departures: none
- `07-run-level-rules`: done after 1 attempt(s)
  - Files changed outside its targets: none
  - Pattern departures: none
- `08-classify-rebaseline-rules`: done after 1 attempt(s)
  - Files changed outside its targets: none
  - Pattern departures: none
- `10-cli-outcome-rules`: done after 1 attempt(s)
  - Files changed outside its targets: none
  - Pattern departures: none
- `11-engine-rig`: done after 2 attempt(s)
  - Files changed outside its targets: none
  - Pattern departures: none
- `16-cli-rig`: done after 1 attempt(s)
  - Files changed outside its targets: `docs/research/no-fake-other-modules/webster-shed.md`, `internal/webstercli/verify_integration_test.go`
  - Pattern departures: none
- `21-cli-cut`: done after 1 attempt(s)
  - Files changed outside its targets: none
  - Pattern departures: none

## Verify gate fixes

- Fixer 1 on rung 1, ending done, was given:

```
Weaver hands this failure to a verify fixer, which fixes it and commits; Weaver then runs the verify again.
Verify gate failed (evaluation 1; the session may be re-prompted 2 time(s)).
The verify command exited with code 1 and named no failing test.
Full log: /home/knatte/Code/loomyard-LYMHUB/test-cut-webster/.lym/verify/verify-14.log
Log tail:
gate test: diff scope from 215fa5d7bb3c40d0eec76610a05363b03fe1457d for tier1
gate test: tier0 is covered by tier1 and not run separately
gate test: tier1 skips TestBoardGuard_NoRawGitImportOrShellOut, TestCSharpFixtures_CompileWithDotnet, TestCrossCompileLinux, TestGitrepoBoundary_PinnedRunCallSites, TestHubGenericStencils_NameNoGoTiers, TestJobTexts_JobPhraseOnlyInItsOwner, TestJobTexts_NoNewRepeatedLine, TestMutationRecord_FabricengineProductionSource, TestNetworkModule_GoModKeepsItsBounds, TestNoDestructiveBypass_FabricengineProductionSource, TestNoUncontainedWrite_FabricengineProductionSource, TestRemoteRefsLock_FabricengineFetchesWritingTrackingRefsGoThroughGitrepo, TestStencils_ClaudeTermsOnlyInClaudePlaces, TestStencils_EveryEngineBlockHasACopyPerEngine, TestStencils_NoSkillLoadInstructions, TestStencils_NoUnboundedAskOperator, TestStencils_OpeningStencilsRenderEditDirective, TestStencils_OpeningStencilsRenderParentDirective, TestTwillStencils_HostNeutral, since no changed file matches their //lym:watch patterns
gate test: tier1 skips TestAgentFiledIssues_NoCreateIssueOutsideSelfreport, TestAgentMessaging_NoEngineTool, TestAnOwnUserRunnerTakesRunsOverThePeerLink, TestBareTemp_NoCreationInTheBareSystemTempDirectory, TestBrowserServer_OnlyTheHubViewStartsOne, TestCSharpFixtures_CompileWithDotnet, TestCheckedCallInvariant_RawSitesMarkedAndPinned, TestConfigStrictness_PinnedCallSiteSets, TestCrossCompileLinux, TestDaemonWakeups_UnboundedWaitsStayAboveTheFloor, TestFarmLeaseFlowsOnOneLiveFarm, TestFarmListenerLifeCycle, TestFarmRunOfADotnetFixtureGetsOnlyThePackagesItLacks, TestFarmRunOfAPythonFixtureReadsTheJUnitFileTheFarmReturns, TestFarmWorktreeFlowsOnOneLiveFarm, TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet, TestGHGuard_NoShellOutOutsideGithubclient, TestGateRedFirst_Dotnet, TestGateTest_DotnetFixture, TestGlyphConversionChokepoint_NoLocalConversion, TestHermeticGitEnv_GitSpawningPackagesHaveTestMain, TestInteractiveSpawn_NoHeadlessClaude, TestLLMTier_OnlyLLMFilesReachAnLLM, TestNetworkModule_EachConcernHasItsOwner, TestNoCgo_NoFileOfTheModuleImportsC, TestPeerLinkDecidesWhichRunsReachAFarm, TestPollingAgainstControlMode, TestPullRequestGuard_OnlyLandingAndTeardown, TestRegistration_AllModulesRegistered, TestRemovedVerbs_NamedNowhere, TestShuttleStop_RemoveStrandOnlyInAllowedPackages, TestSpawnObservability_ProductionSpawnsAreLogged, TestSpawnRole_NoInlineRoleLiteral, TestTestOnlyCode_EveryProductionFunctionIsReachableFromAMain, TestTierPurity_UntaggedTestsSpawnNothing, TestTierTags_OneTierPerTestFile, TestTmuxIsolation_EveryTestPackageRunsThroughTestmainMain, TestTolerantRecords_NoStrictJSONDecode, TestTreeSitterLink_OnlyAllowedTestBinariesLinkIt, TestTypingLag, TestVerifiedTree_NoOtherVerifyRunCaller, TestVerifiedTree_NoRetiredMarker, since their //lym:only markers do not name --gate "webster"
{"error":"gate test: the call's host is farm, and no listed peer can take tier1: the peer septim: the farm on septim takes no run of this hub: the farm runs lym build 3c205b29df1f and this hub's is build eb04cb4e8217, and this machine holds no verified release; way forward: the hub's gate runs stay on this machine until the farm offers a release this machine installs, or until a newer signed release reaches the farm machine, or the operator's newer `lym` is installed there by a run of the peer setup script that `lym peer start` writes and prints on that machine, from a shell outside any lym session; the farm's offer installs its release here when this machine may take it; way forward: take the step each peer's cause names on that peer, such as `lym peer serve on`, its approval of this machine or its own keep-off removal, or connect a listed peer, which `lym gate status` shows","ok":false}
```

- Fixer 2 on rung 2, ending done, was given:

```
Weaver hands this failure to a verify fixer, which fixes it and commits; Weaver then runs the verify again.
Verify gate failed (evaluation 2; the session may be re-prompted 2 time(s)).
The verify command exited with code 1 and named no failing test.
Full log: /home/knatte/Code/loomyard-LYMHUB/test-cut-webster/.lym/verify/verify-16.log
Log tail:
gate test: diff scope from 215fa5d7bb3c40d0eec76610a05363b03fe1457d for tier1
gate test: tier0 is covered by tier1 and not run separately
gate test: tier1 skips TestBoardGuard_NoRawGitImportOrShellOut, TestCSharpFixtures_CompileWithDotnet, TestCrossCompileLinux, TestGitrepoBoundary_PinnedRunCallSites, TestHubGenericStencils_NameNoGoTiers, TestJobTexts_JobPhraseOnlyInItsOwner, TestJobTexts_NoNewRepeatedLine, TestMutationRecord_FabricengineProductionSource, TestNetworkModule_GoModKeepsItsBounds, TestNoDestructiveBypass_FabricengineProductionSource, TestNoUncontainedWrite_FabricengineProductionSource, TestRemoteRefsLock_FabricengineFetchesWritingTrackingRefsGoThroughGitrepo, TestStencils_ClaudeTermsOnlyInClaudePlaces, TestStencils_EveryEngineBlockHasACopyPerEngine, TestStencils_NoSkillLoadInstructions, TestStencils_NoUnboundedAskOperator, TestStencils_OpeningStencilsRenderEditDirective, TestStencils_OpeningStencilsRenderParentDirective, TestTwillStencils_HostNeutral, since no changed file matches their //lym:watch patterns
gate test: tier1 skips TestAgentFiledIssues_NoCreateIssueOutsideSelfreport, TestAgentMessaging_NoEngineTool, TestAnOwnUserRunnerTakesRunsOverThePeerLink, TestBareTemp_NoCreationInTheBareSystemTempDirectory, TestBrowserServer_OnlyTheHubViewStartsOne, TestCSharpFixtures_CompileWithDotnet, TestCheckedCallInvariant_RawSitesMarkedAndPinned, TestConfigStrictness_PinnedCallSiteSets, TestCrossCompileLinux, TestDaemonWakeups_UnboundedWaitsStayAboveTheFloor, TestFarmLeaseFlowsOnOneLiveFarm, TestFarmListenerLifeCycle, TestFarmRunOfADotnetFixtureGetsOnlyThePackagesItLacks, TestFarmRunOfAPythonFixtureReadsTheJUnitFileTheFarmReturns, TestFarmWorktreeFlowsOnOneLiveFarm, TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet, TestGHGuard_NoShellOutOutsideGithubclient, TestGateRedFirst_Dotnet, TestGateTest_DotnetFixture, TestGlyphConversionChokepoint_NoLocalConversion, TestHermeticGitEnv_GitSpawningPackagesHaveTestMain, TestInteractiveSpawn_NoHeadlessClaude, TestLLMTier_OnlyLLMFilesReachAnLLM, TestNetworkModule_EachConcernHasItsOwner, TestNoCgo_NoFileOfTheModuleImportsC, TestPeerLinkDecidesWhichRunsReachAFarm, TestPollingAgainstControlMode, TestPullRequestGuard_OnlyLandingAndTeardown, TestRegistration_AllModulesRegistered, TestRemovedVerbs_NamedNowhere, TestShuttleStop_RemoveStrandOnlyInAllowedPackages, TestSpawnObservability_ProductionSpawnsAreLogged, TestSpawnRole_NoInlineRoleLiteral, TestTestOnlyCode_EveryProductionFunctionIsReachableFromAMain, TestTierPurity_UntaggedTestsSpawnNothing, TestTierTags_OneTierPerTestFile, TestTmuxIsolation_EveryTestPackageRunsThroughTestmainMain, TestTolerantRecords_NoStrictJSONDecode, TestTreeSitterLink_OnlyAllowedTestBinariesLinkIt, TestTypingLag, TestVerifiedTree_NoOtherVerifyRunCaller, TestVerifiedTree_NoRetiredMarker, since their //lym:only markers do not name --gate "webster"
{"error":"gate test: the call's host is farm, and no listed peer can take tier1: the peer septim: the farm on septim takes no run of this hub: the farm runs lym build 3c205b29df1f and this hub's is build eb04cb4e8217, and this machine holds no verified release; way forward: the hub's gate runs stay on this machine until the farm offers a release this machine installs, or until a newer signed release reaches the farm machine, or the operator's newer `lym` is installed there by a run of the peer setup script that `lym peer start` writes and prints on that machine, from a shell outside any lym session; the farm's offer installs its release here when this machine may take it; way forward: take the step each peer's cause names on that peer, such as `lym peer serve on`, its approval of this machine or its own keep-off removal, or connect a listed peer, which `lym gate status` shows","ok":false}
```

- Fixer 3 on rung 2, ending done, was given:

```
Weaver hands this failure to a verify fixer, which fixes it and commits; Weaver then runs the verify again.
Verify gate failed (evaluation 1; the session may be re-prompted 2 time(s)).
The verify command exited with code 1 and named no failing test.
Full log: /home/knatte/Code/loomyard-LYMHUB/test-cut-webster/.lym/verify/verify-20.log
Log tail:
gate test: diff scope from 215fa5d7bb3c40d0eec76610a05363b03fe1457d for tier1
gate test: tier0 is covered by tier1 and not run separately
gate test: tier1 skips TestBoardGuard_NoRawGitImportOrShellOut, TestCSharpFixtures_CompileWithDotnet, TestCrossCompileLinux, TestGitrepoBoundary_PinnedRunCallSites, TestHubGenericStencils_NameNoGoTiers, TestJobTexts_JobPhraseOnlyInItsOwner, TestJobTexts_NoNewRepeatedLine, TestMutationRecord_FabricengineProductionSource, TestNetworkModule_GoModKeepsItsBounds, TestNoDestructiveBypass_FabricengineProductionSource, TestNoUncontainedWrite_FabricengineProductionSource, TestRemoteRefsLock_FabricengineFetchesWritingTrackingRefsGoThroughGitrepo, TestStencils_ClaudeTermsOnlyInClaudePlaces, TestStencils_EveryEngineBlockHasACopyPerEngine, TestStencils_NoSkillLoadInstructions, TestStencils_NoUnboundedAskOperator, TestStencils_OpeningStencilsRenderEditDirective, TestStencils_OpeningStencilsRenderParentDirective, TestTwillStencils_HostNeutral, since no changed file matches their //lym:watch patterns
gate test: tier1 skips TestAgentFiledIssues_NoCreateIssueOutsideSelfreport, TestAgentMessaging_NoEngineTool, TestAnOwnUserRunnerTakesRunsOverThePeerLink, TestBareTemp_NoCreationInTheBareSystemTempDirectory, TestBrowserServer_OnlyTheHubViewStartsOne, TestCSharpFixtures_CompileWithDotnet, TestCheckedCallInvariant_RawSitesMarkedAndPinned, TestConfigStrictness_PinnedCallSiteSets, TestCrossCompileLinux, TestDaemonWakeups_UnboundedWaitsStayAboveTheFloor, TestFarmLeaseFlowsOnOneLiveFarm, TestFarmListenerLifeCycle, TestFarmRunOfADotnetFixtureGetsOnlyThePackagesItLacks, TestFarmRunOfAPythonFixtureReadsTheJUnitFileTheFarmReturns, TestFarmWorktreeFlowsOnOneLiveFarm, TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet, TestGHGuard_NoShellOutOutsideGithubclient, TestGateRedFirst_Dotnet, TestGateTest_DotnetFixture, TestGlyphConversionChokepoint_NoLocalConversion, TestHermeticGitEnv_GitSpawningPackagesHaveTestMain, TestInteractiveSpawn_NoHeadlessClaude, TestLLMTier_OnlyLLMFilesReachAnLLM, TestNetworkModule_EachConcernHasItsOwner, TestNoCgo_NoFileOfTheModuleImportsC, TestPeerLinkDecidesWhichRunsReachAFarm, TestPollingAgainstControlMode, TestPullRequestGuard_OnlyLandingAndTeardown, TestRegistration_AllModulesRegistered, TestRemovedVerbs_NamedNowhere, TestShuttleStop_RemoveStrandOnlyInAllowedPackages, TestSpawnObservability_ProductionSpawnsAreLogged, TestSpawnRole_NoInlineRoleLiteral, TestTestOnlyCode_EveryProductionFunctionIsReachableFromAMain, TestTierPurity_UntaggedTestsSpawnNothing, TestTierTags_OneTierPerTestFile, TestTmuxIsolation_EveryTestPackageRunsThroughTestmainMain, TestTolerantRecords_NoStrictJSONDecode, TestTreeSitterLink_OnlyAllowedTestBinariesLinkIt, TestTypingLag, TestVerifiedTree_NoOtherVerifyRunCaller, TestVerifiedTree_NoRetiredMarker, since their //lym:only markers do not name --gate "webster"
{"error":"gate test: the call's host is farm, and no listed peer can take tier1: the peer septim: the farm on septim takes no run of this hub: the farm runs lym build 3c205b29df1f and this hub's is build eb04cb4e8217, and this machine holds no verified release; way forward: the hub's gate runs stay on this machine until the farm offers a release this machine installs, or until a newer signed release reaches the farm machine, or the operator's newer `lym` is installed there by a run of the peer setup script that `lym peer start` writes and prints on that machine, from a shell outside any lym session; the farm's offer installs its release here when this machine may take it; way forward: take the step each peer's cause names on that peer, such as `lym peer serve on`, its approval of this machine or its own keep-off removal, or connect a listed peer, which `lym gate status` shows","ok":false}
```

