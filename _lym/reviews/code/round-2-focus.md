---
round: 2
focus:
  - "Settle whether the diff does what the board entry's second Work bullet asks: move decisions still driven through live hubs or a local live farm into internal/gatecore or internal/farmcore tier0 rows, share rigs and built binaries across tests, and keep few broad tests for what a live rig alone shows. Look at runFallbackCase in internal/gatecli/farmroute_integration_linux_test.go, runAttemptRows, TestFarmLeaseFlowsOnOneLiveFarm and TestFarmWorktreeFlowsOnOneLiveFarm. Where a live test remains, check whether the diff or _lym/landing/summary.md shows why it needs its rig."
  - "Where an assertion was moved or dropped from a live gatecli test, check that a test still holds the same behaviour no looser."
  - "Check each time-saving and memory-bound claim in _lym/landing/summary.md against the figures it gives: whether before and after runs are comparable, whether they hold for the code at HEAD, and what the unit weights now admit at once."
  - "In internal/gatecli/heavytree_test.go, check that the unit weights, their doc comment, startGate in test_integration_test.go and the call sites of holdHeavyTree agree, and that any test of the ordered hand-out would fail on an unordered one without relying on real-time waits."
---
