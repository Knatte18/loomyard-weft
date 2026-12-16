---
round: 2
focus:
  - "_lym/landing/summary.md, sections Design decisions and To check by hand: does the change description state after-cut timings (the merged flow TestSmokeTentedCallerReachesTheHostOnlyThroughTheBroker in internal/creelcli/smoke_broker_test.go, and the whole internal/creelcli package at tier 2) that were measured on the current tree, and do they meet the decision record's acceptance of the package within the default 60 s budget? If the timing is not shown, or it is over budget, is the flow cut further or the shortfall stated honestly?"
  - "_lym/landing/summary.md, To check by hand section, against the Design decisions section and the comment on brokerKeepWarmCap at internal/creelcli/smoke_broker_test.go: do these places agree about whether the 3 s keep-warm cap has a measured margin on a loaded machine?"
---

Both entries concern the amendment's change description and the tier-2 timing of the merged flow. Check any further cut to the flow against the tier-1 tests that hold the dropped corners.
