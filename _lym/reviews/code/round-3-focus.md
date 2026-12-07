---
round: 3
focus:
  - "Do the after times in docs/research/speed/test-time-remeasure-2026-12-06/report.md (preamble outcome), the test-time-remeasure-2026-12-06 Outcome line in docs/research/README.md and the Times table of _lym/landing/summary.md come from a commit that holds the final internal/gatecli test files (eb6d1f29c and aab582d56 changed them after fe0fd7b34), do the three places agree, and does every statement about the measured commit and any crashed or rerun call match?"
  - "TestFarmRunOfADotnetFixtureGetsOnlyThePackagesItLacks in internal/gatecli/farmdotnet_integration_linux_test.go: a farm run in subtest TheFarmGetsWhatItLacksOnceAndPassesBothTests can abort the CLR (0x80131506, exit 134) and rerun locally, seen on both the first and the second farm run. What does the branch now do or say about it (_lym/landing/summary.md Design decisions, any recorded ruling in _lym/discussion/decision-record.md), and is that accurate against the code?"
---
