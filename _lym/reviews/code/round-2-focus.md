---
round: 2
focus:
  - "internal/gatecli/farmdotnet_integration_linux_test.go, subtest TheFarmGetsWhatItLacksOnceAndPassesBothTests of TestFarmRunOfADotnetFixtureGetsOnlyThePackagesItLacks: does its second farm run still crash the CLR (Internal CLR error 0x80131506, exit 134, SIGABRT) and re-run locally? Run lym gate test --wait --no-carry --host local --tier 1 ./internal/gatecli -- -run TestFarmRunOfADotnetFixtureGetsOnlyThePackagesItLacks -count=3 -v and settle whether all three runs pass on the farm, and whether any change made for it removes the cause rather than hiding it."
  - "internal/gatecli/farmdotnet_integration_linux_test.go, the farm record check in TheFarmGetsWhatItLacksOnceAndPassesBothTests: does it check the record's Command, RunDir and Discovered against independent literal values, not values rendered by the code under test, or does a commit carry a Loosened-Check: trailer naming those fields and a measured cause?"
  - "internal/gatecli/farmattempt.go, where runFarmAttempt passes ResultsFile and ResultsWhole to farmcore: does a test reach that mapping, such as a runAttemptRows row in internal/gatecli/farmattempt_integration_linux_test.go for a gateslot.CounterPytest tier with gateslot.ResultsJUnit whose command writes no JUnit file and which wants no verdict?"
---

Each entry restates a site where the diff removed a test run or check, or where a test fails most runs.
