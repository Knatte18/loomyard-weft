---
round: 2
focus:
  - "internal/creelcli/smoke_broker_test.go, `brokerKeepWarmCap` and the steps of `TestSmokeTentedCallerReachesTheHostOnlyThroughTheBroker` that wait out the short cap: does the value, with the comment beside it, rest on a measured time-to-answer for a brokered `shuttle run` under a loaded tier2 run, and does the cap still clear that answer with margin?"
  - "internal/creelcli package run time: if the short cap changed, does the package still finish within 60 s alone with no `package_budget_exempt` entry naming `internal/creelcli`, and does the change description state the cost of the change?"
---

Focus covers where the cap value is grounded and the budget it spends.
