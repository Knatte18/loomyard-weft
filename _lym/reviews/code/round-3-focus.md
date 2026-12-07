---
round: 3
focus:
  - "In internal/gatecli/farmroute_integration_linux_test.go, fallbackCases: do the runner-crash, resource-shortage and budget re-run rows still run on the live lease farm, and for each that does, what does it show that a scripted lease (such as endedLease in farmattempt_test.go) cannot? For each row moved off, is every dropped assertion held no looser elsewhere?"
  - "TestGateTest_LiveFlowsOverOneHub in internal/gatecli/test_integration_test.go, the newScopesHub flows in scopes_integration_test.go and the newScopesHub flow in budget_integration_test.go: which steps check a pure decision made in internal/gatecore that a tier0 row could hold, and does _lym/landing/summary.md say for each live-hub flow left what only a live hub shows?"
  - "_lym/landing/summary.md, claims on tree weights: does each stated change in a test's share of the unit bound match heavytree_test.go and its holdHeavyTree call sites, including TestFarmListenAuthenticatesTheFarm and newStartScriptRig, which held farmTreeUnits before?"
  - "_lym/landing/summary.md, measured figures: does each claimed time cut name the commit it was measured on, and does the code that figure measured still match HEAD?"
---
