---
round: 3
focus:
  - "internal/reedcli tier2 package time: run `lym gate test --wait --no-carry --host local --tier 2 ./internal/reedcli -- -count=1 -v` and settle whether the package reaches the board entry's 15 s target, and whether the slowest parallel tests (TestSmokeSessionReconcile, TestWatchdogReap, TestSmokeOrphanSession, TestSmokeColdStart, TestSmokeSelvage) were split or moved to tier0 without dropping an assertion the base held."
  - "_lym/landing/summary.md Measurements table: settle whether its After column holds two runs per tier on the final commit for both reedcli and reedengine, and whether any sentence still says the figures predate the review round."
  - "internal/reedengine/strand.go `AddStrandUnless` call to `logColdAddAttribution`: settle whether a test drives a real cold-booting add and fails when the booted value passed is false, and whether the doc comment of TestLogColdAddAttribution_NamesTheSocketAndSessionOnlyWhenTheAddBooted in strandplan_test.go still repeats itself."
---

Round 3 checks the two open items from round 2 only; every other earlier finding is resolved.
