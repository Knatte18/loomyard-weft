# Plan: cut the landing and fabric packages' tests to core rows and broad flows

## Batches

- `01-measure-before`: done after 1 attempt(s)
  - Files changed outside its targets: none
  - Pattern departures: none
- `02-landingcore-finalize-steps`: done after 1 attempt(s)
  - Files changed outside its targets: `internal/landingshed/finalize_dirtyparent.go`, `internal/landingshed/finalize_land.go`, `internal/landingshed/stuck.go`
  - Pattern departures: none
- `03-landingcore-queue-choices`: done after 1 attempt(s)
  - Files changed outside its targets: `internal/landingshed/finalize_batch.go`, `internal/landingshed/finalize_gather.go`
  - Pattern departures: none
- `04-landingcore-gate-fixer-choices`: done after 1 attempt(s)
  - Files changed outside its targets: `internal/landingshed/verifygate.go`
  - Pattern departures: none
- `05-landingcore-owner-preverify`: done after 1 attempt(s)
  - Files changed outside its targets: `internal/landingshed/finalize_owner.go`, `internal/landingshed/stuck.go`
  - Pattern departures: none
- `06-landingcore-prreview-choices`: done after 1 attempt(s)
  - Files changed outside its targets: `internal/landingcore/prmerge.go`, `internal/landingshed/finalize_pr.go`, `internal/landingshed/prreview.go`
  - Pattern departures: none
- `07-landingcore-guard-premerge-align`: done after 1 attempt(s)
  - Files changed outside its targets: `internal/landingshed/parentguard.go`
  - Pattern departures: none
- `08-landingshed-rig-flow`: done after 1 attempt(s)
  - Files changed outside its targets: `internal/landingshed/broadrig_test.go`
  - Pattern departures: none
- `10-fabriccore-destroy-ownership`: done after 1 attempt(s)
  - Files changed outside its targets: `internal/fabricengine/destroygate.go`
  - Pattern departures: none
- `11-fabriccore-host-git-rules`: done after 1 attempt(s)
  - Files changed outside its targets: `internal/fabricengine/hostrecords.go`
  - Pattern departures: none
- `12-fabriccore-engine-misc-rules`: done after 1 attempt(s)
  - Files changed outside its targets: `internal/fabriccore/ownerarchive.go`, `internal/fabricengine/leftovers.go`
  - Pattern departures: none
- `13-fabriccore-anchor-remove-rules`: done after 1 attempt(s)
  - Files changed outside its targets: `internal/fabriccli/remove.go`
  - Pattern departures: none
- `14-fabriccli-rig-flows`: done after 1 attempt(s)
  - Files changed outside its targets: none
  - Pattern departures: none
- `15-pairteardown-rules`: done after 1 attempt(s)
  - Files changed outside its targets: none
  - Pattern departures: none
- `16-pairteardown-rig-flow`: done after 1 attempt(s)
  - Files changed outside its targets: none
  - Pattern departures: none
- `17-gitrepo-rules`: done after 1 attempt(s)
  - Files changed outside its targets: none
  - Pattern departures: none
- `18-gitrepo-rig-flows`: done after 1 attempt(s)
  - Files changed outside its targets: none
  - Pattern departures: none
- `21-pairteardown-cut`: done after 1 attempt(s)
  - Files changed outside its targets: none
  - Pattern departures: none
- `23-gitrepo-cut`: done after 1 attempt(s)
  - Files changed outside its targets: none
  - Pattern departures: none

## Verify gate fixes

- Fixer 1 on rung 1, ending done, was given:

```
Weaver hands this failure to a verify fixer, which fixes it and commits; Weaver then runs the verify again.
Verify gate failed (evaluation 1; the session may be re-prompted 2 time(s)).
The verify command exited with code 1 and named no failing test.
Full log: /home/knatte/Code/loomyard-LYMHUB/test-cut-landing-fabric/.lym/verify/verify-22.log
Log tail:
gate test: diff scope from 255c945f48646f30b8c6296984d00b969416bd0a for tier1
gate test: tier0 is covered by tier1 and not run separately
gate test: tier1 skips TestBannedDeclarations_CliPackagesCallIntoCliwire, TestBoardGuard_NoRawGitImportOrShellOut, TestCSharpFixtures_CompileWithDotnet, TestCrossCompileLinux, TestCwdMutationGuard_NotVacuous, TestHubGenericStencils_NameNoGoTiers, TestJobTexts_JobPhraseOnlyInItsOwner, TestJobTexts_NoNewRepeatedLine, TestNetworkModule_GoModKeepsItsBounds, TestNoDeniedRecovery_ScannedSurfaceHasNone, TestNoRawGitMutation_WebsterProductionSource, TestPlanOpScan_RealTreeClean, TestRefKindScan_RealTreeClean, TestStencils_ClaudeTermsOnlyInClaudePlaces, TestStencils_EveryEngineBlockHasACopyPerEngine, TestStencils_NameGoValues, TestStencils_NoSkillLoadInstructions, TestStencils_NoUnboundedAskOperator, TestStencils_OpeningStencilsRenderEditDirective, TestStencils_OpeningStencilsRenderParentDirective, TestTwillStencils_HostNeutral, TestWebsterRetiredSteps_ScannedSurfaceHasNone, since no changed file matches their //lym:watch patterns
gate test: tier1 skips TestAgentFiledIssues_NoCreateIssueOutsideSelfreport, TestAgentMessaging_NoEngineTool, TestAnOwnUserRunnerTakesRunsOverThePeerLink, TestBareTemp_NoCreationInTheBareSystemTempDirectory, TestBrowserServer_OnlyTheHubViewStartsOne, TestCSharpFixtures_CompileWithDotnet, TestCheckedCallInvariant_RawSitesMarkedAndPinned, TestConfigStrictness_PinnedCallSiteSets, TestCrossCompileLinux, TestDaemonWakeups_UnboundedWaitsStayAboveTheFloor, TestFarmLeaseFlowsOnOneLiveFarm, TestFarmListenerLifeCycle, TestFarmRunOfADotnetFixtureGetsOnlyThePackagesItLacks, TestFarmRunOfAPythonFixtureReadsTheJUnitFileTheFarmReturns, TestFarmWorktreeFlowsOnOneLiveFarm, TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet, TestGHGuard_NoShellOutOutsideGithubclient, TestGateRedFirst_Dotnet, TestGateTest_DotnetFixture, TestGlyphConversionChokepoint_NoLocalConversion, TestHermeticGitEnv_GitSpawningPackagesHaveTestMain, TestInteractiveSpawn_NoHeadlessClaude, TestLLMTier_OnlyLLMFilesReachAnLLM, TestNetworkModule_EachConcernHasItsOwner, TestNoCgo_NoFileOfTheModuleImportsC, TestPeerLinkDecidesWhichRunsReachAFarm, TestPollingAgainstControlMode, TestPullRequestGuard_OnlyLandingAndTeardown, TestRegistration_AllModulesRegistered, TestRemovedVerbs_NamedNowhere, TestShuttleStop_RemoveStrandOnlyInAllowedPackages, TestSpawnObservability_ProductionSpawnsAreLogged, TestSpawnRole_NoInlineRoleLiteral, TestTestOnlyCode_EveryProductionFunctionIsReachableFromAMain, TestTierPurity_UntaggedTestsSpawnNothing, TestTierTags_OneTierPerTestFile, TestTmuxIsolation_EveryTestPackageRunsThroughTestmainMain, TestTolerantRecords_NoStrictJSONDecode, TestTreeSitterLink_OnlyAllowedTestBinariesLinkIt, TestTypingLag, TestVerifiedTree_NoOtherVerifyRunCaller, TestVerifiedTree_NoRetiredMarker, since their //lym:only markers do not name --gate "webster"
gate test: tier1 waits for a listed peer that can take it: a start of the farm's server over SSH began at 2026-12-20T11:46:42+01:00, and no farm has dialled since: a farm is expected to dial the listener soon
{"error":"gate test: the call's host is farm, and no listed peer can take tier1: the peer septim: no farm is connected to the farm listener; way forward: take the step each peer's cause names on that peer, such as `lym peer serve on`, its approval of this machine or its own keep-off removal, or connect a listed peer, which `lym gate status` shows","ok":false}
```

- Fixer 2 on rung 2, ending done, was given:

```
Weaver hands this failure to a verify fixer, which fixes it and commits; Weaver then runs the verify again.
Verify gate failed (evaluation 2; the session may be re-prompted 2 time(s)).
The verify command exited with code 1 and named no failing test.
Full log: /home/knatte/Code/loomyard-LYMHUB/test-cut-landing-fabric/.lym/verify/verify-24.log
Log tail:
gate test: diff scope from 255c945f48646f30b8c6296984d00b969416bd0a for tier1
gate test: tier0 is covered by tier1 and not run separately
gate test: tier1 skips TestBannedDeclarations_CliPackagesCallIntoCliwire, TestBoardGuard_NoRawGitImportOrShellOut, TestCSharpFixtures_CompileWithDotnet, TestCrossCompileLinux, TestCwdMutationGuard_NotVacuous, TestHubGenericStencils_NameNoGoTiers, TestJobTexts_JobPhraseOnlyInItsOwner, TestJobTexts_NoNewRepeatedLine, TestNetworkModule_GoModKeepsItsBounds, TestNoDeniedRecovery_ScannedSurfaceHasNone, TestNoRawGitMutation_WebsterProductionSource, TestPlanOpScan_RealTreeClean, TestRefKindScan_RealTreeClean, TestStencils_ClaudeTermsOnlyInClaudePlaces, TestStencils_EveryEngineBlockHasACopyPerEngine, TestStencils_NameGoValues, TestStencils_NoSkillLoadInstructions, TestStencils_NoUnboundedAskOperator, TestStencils_OpeningStencilsRenderEditDirective, TestStencils_OpeningStencilsRenderParentDirective, TestTwillStencils_HostNeutral, TestWebsterRetiredSteps_ScannedSurfaceHasNone, since no changed file matches their //lym:watch patterns
gate test: tier1 skips TestAgentFiledIssues_NoCreateIssueOutsideSelfreport, TestAgentMessaging_NoEngineTool, TestAnOwnUserRunnerTakesRunsOverThePeerLink, TestBareTemp_NoCreationInTheBareSystemTempDirectory, TestBrowserServer_OnlyTheHubViewStartsOne, TestCSharpFixtures_CompileWithDotnet, TestCheckedCallInvariant_RawSitesMarkedAndPinned, TestConfigStrictness_PinnedCallSiteSets, TestCrossCompileLinux, TestDaemonWakeups_UnboundedWaitsStayAboveTheFloor, TestFarmLeaseFlowsOnOneLiveFarm, TestFarmListenerLifeCycle, TestFarmRunOfADotnetFixtureGetsOnlyThePackagesItLacks, TestFarmRunOfAPythonFixtureReadsTheJUnitFileTheFarmReturns, TestFarmWorktreeFlowsOnOneLiveFarm, TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet, TestGHGuard_NoShellOutOutsideGithubclient, TestGateRedFirst_Dotnet, TestGateTest_DotnetFixture, TestGlyphConversionChokepoint_NoLocalConversion, TestHermeticGitEnv_GitSpawningPackagesHaveTestMain, TestInteractiveSpawn_NoHeadlessClaude, TestLLMTier_OnlyLLMFilesReachAnLLM, TestNetworkModule_EachConcernHasItsOwner, TestNoCgo_NoFileOfTheModuleImportsC, TestPeerLinkDecidesWhichRunsReachAFarm, TestPollingAgainstControlMode, TestPullRequestGuard_OnlyLandingAndTeardown, TestRegistration_AllModulesRegistered, TestRemovedVerbs_NamedNowhere, TestShuttleStop_RemoveStrandOnlyInAllowedPackages, TestSpawnObservability_ProductionSpawnsAreLogged, TestSpawnRole_NoInlineRoleLiteral, TestTestOnlyCode_EveryProductionFunctionIsReachableFromAMain, TestTierPurity_UntaggedTestsSpawnNothing, TestTierTags_OneTierPerTestFile, TestTmuxIsolation_EveryTestPackageRunsThroughTestmainMain, TestTolerantRecords_NoStrictJSONDecode, TestTreeSitterLink_OnlyAllowedTestBinariesLinkIt, TestTypingLag, TestVerifiedTree_NoOtherVerifyRunCaller, TestVerifiedTree_NoRetiredMarker, since their //lym:only markers do not name --gate "webster"
gate test: tier1 waits for a listed peer that can take it: a start of the farm's server over SSH began at 2026-12-20T11:48:50+01:00, and no farm has dialled since: a farm is expected to dial the listener soon
{"error":"gate test: the call's host is farm, and no listed peer can take tier1: the peer septim: no farm is connected to the farm listener; way forward: take the step each peer's cause names on that peer, such as `lym peer serve on`, its approval of this machine or its own keep-off removal, or connect a listed peer, which `lym gate status` shows","ok":false}
```

- Fixer 3 on rung 2, ending done, was given:

```
Weaver hands this failure to a verify fixer, which fixes it and commits; Weaver then runs the verify again.
Verify gate failed (evaluation 1; the session may be re-prompted 2 time(s)).
The verify command exited with code 1 and named no failing test.
Full log: /home/knatte/Code/loomyard-LYMHUB/test-cut-landing-fabric/.lym/verify/verify-28.log
Log tail:
gate test: diff scope from 255c945f48646f30b8c6296984d00b969416bd0a for tier1
gate test: tier0 is covered by tier1 and not run separately
gate test: tier1 skips TestBannedDeclarations_CliPackagesCallIntoCliwire, TestBoardGuard_NoRawGitImportOrShellOut, TestCSharpFixtures_CompileWithDotnet, TestCrossCompileLinux, TestCwdMutationGuard_NotVacuous, TestHubGenericStencils_NameNoGoTiers, TestJobTexts_JobPhraseOnlyInItsOwner, TestJobTexts_NoNewRepeatedLine, TestNetworkModule_GoModKeepsItsBounds, TestNoDeniedRecovery_ScannedSurfaceHasNone, TestNoRawGitMutation_WebsterProductionSource, TestPlanOpScan_RealTreeClean, TestRefKindScan_RealTreeClean, TestStencils_ClaudeTermsOnlyInClaudePlaces, TestStencils_EveryEngineBlockHasACopyPerEngine, TestStencils_NameGoValues, TestStencils_NoSkillLoadInstructions, TestStencils_NoUnboundedAskOperator, TestStencils_OpeningStencilsRenderEditDirective, TestStencils_OpeningStencilsRenderParentDirective, TestTwillStencils_HostNeutral, TestWebsterRetiredSteps_ScannedSurfaceHasNone, since no changed file matches their //lym:watch patterns
gate test: tier1 skips TestAgentFiledIssues_NoCreateIssueOutsideSelfreport, TestAgentMessaging_NoEngineTool, TestAnOwnUserRunnerTakesRunsOverThePeerLink, TestBareTemp_NoCreationInTheBareSystemTempDirectory, TestBrowserServer_OnlyTheHubViewStartsOne, TestCSharpFixtures_CompileWithDotnet, TestCheckedCallInvariant_RawSitesMarkedAndPinned, TestConfigStrictness_PinnedCallSiteSets, TestCrossCompileLinux, TestDaemonWakeups_UnboundedWaitsStayAboveTheFloor, TestFarmLeaseFlowsOnOneLiveFarm, TestFarmListenerLifeCycle, TestFarmRunOfADotnetFixtureGetsOnlyThePackagesItLacks, TestFarmRunOfAPythonFixtureReadsTheJUnitFileTheFarmReturns, TestFarmWorktreeFlowsOnOneLiveFarm, TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet, TestGHGuard_NoShellOutOutsideGithubclient, TestGateRedFirst_Dotnet, TestGateTest_DotnetFixture, TestGlyphConversionChokepoint_NoLocalConversion, TestHermeticGitEnv_GitSpawningPackagesHaveTestMain, TestInteractiveSpawn_NoHeadlessClaude, TestLLMTier_OnlyLLMFilesReachAnLLM, TestNetworkModule_EachConcernHasItsOwner, TestNoCgo_NoFileOfTheModuleImportsC, TestPeerLinkDecidesWhichRunsReachAFarm, TestPollingAgainstControlMode, TestPullRequestGuard_OnlyLandingAndTeardown, TestRegistration_AllModulesRegistered, TestRemovedVerbs_NamedNowhere, TestShuttleStop_RemoveStrandOnlyInAllowedPackages, TestSpawnObservability_ProductionSpawnsAreLogged, TestSpawnRole_NoInlineRoleLiteral, TestTestOnlyCode_EveryProductionFunctionIsReachableFromAMain, TestTierPurity_UntaggedTestsSpawnNothing, TestTierTags_OneTierPerTestFile, TestTmuxIsolation_EveryTestPackageRunsThroughTestmainMain, TestTolerantRecords_NoStrictJSONDecode, TestTreeSitterLink_OnlyAllowedTestBinariesLinkIt, TestTypingLag, TestVerifiedTree_NoOtherVerifyRunCaller, TestVerifiedTree_NoRetiredMarker, since their //lym:only markers do not name --gate "webster"
gate test: tier1 waits for a listed peer that can take it: a start of the farm's server over SSH began at 2026-12-20T11:53:07+01:00, and no farm has dialled since: a farm is expected to dial the listener soon
{"error":"gate test: the call's host is farm, and no listed peer can take tier1: the peer septim: no farm is connected to the farm listener; way forward: take the step each peer's cause names on that peer, such as `lym peer serve on`, its approval of this machine or its own keep-off removal, or connect a listed peer, which `lym gate status` shows","ok":false}
```

