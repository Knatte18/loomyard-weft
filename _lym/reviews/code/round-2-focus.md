---
round: 2
focus:
  - "internal/gatecli/farmroute.go, runSkippedHere and rerunOnLocalSlots: for each way the tests the farm skipped can fail to run on this machine (no slots, slot refusal, refused or failed build, refused start, skipping again), what exit code, outcome, message and carry does the tier get, and do internal/gatecli/farmdoc.go, docs/gate-farm.md and _lym/landing/summary.md say the same?"
  - "internal/gatecli/farmroute_integration_linux_test.go, fallbackCases and runFallbackCase: would the tests catch a moved test failing here under a farm pass, or a tier with unrun tests being carried?"
  - "internal/gatecli/farmroute.go, skippedTestsRun and the record merge in runSkippedHere: is the test selection correct when the call's own args hold -args, and do the merged counts and launches describe what ran?"
  - "contracts/stencils/beam/beam-fragment-board-tidy-upkeep.md, docs/gate-farm.md, internal/gatecore/green.go and internal/gatecli/counters_test.go: does the wording about skips cover missing host capabilities as well as missing programs wherever the code treats both alike?"
---
