---
round: 1
focus:
  - "Removed umask test (farmdotnetumask_integration_linux_test.go) against TestFarmRunOfADotnetFixtureGetsOnlyThePackagesItLacks: does the surviving test still prove everything the removed one did? Compare their tiergate levels, rig setup (own caches against shared ones, what the farm server unpacks or restores under umask 077) and assertions, and check that the new doc and header comments match the code."
  - "dotnetBuildSteps folded into TestGateTest_FailureAndObserverFlows: check what f.step resets between steps, and whether hub state, config, edits, run records or held units left by the earlier steps could change what the three dotnet steps prove, or hide a failure in them. Check that the file's and functions' comments still describe what runs."
  - "Once-per-binary dotnet probe in dotnetfixture_integration_test.go: compare probeDotnetTestPackages with the per-test code it replaces (working directory, environment, temp directory lifetime, failure reporting to every caller, use of the first caller's dotnet path) and settle whether any caller now checks less than before."
  - "Change description (_lym/landing/summary.md) against the record's Measure section: are the before and after figures taken from comparable cases and sources, do the claimed cause and size of the drop follow from them, and do its statements about levels, step counts and unit weights agree with the code?"
---

Seed focus only; no round has been judged yet.
The diff is three test-only commits, so the main risk is a fold or a shared probe that quietly proves less than what it replaced.
