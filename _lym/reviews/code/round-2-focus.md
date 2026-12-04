---
round: 2
focus:
  - "internal/gatecli/farm_test.go, TestListenerLeaserFarm_ACallThatAsksForTheFarmAwaitsAnExpectedDial, with the listenerLeaser clock in internal/gatecli/farmroute.go and its construction sites: does any new or changed test hand-write or edit a record farmlisten owns (PATTERN-test-stand-ins), does every construction site supply the clock, and does each table row still fail when the behaviour it names is broken?"
  - "The FirstDialGrace doc comment in internal/farmlisten/state.go, read against the dial order and per-candidate dial timeout in internal/farmserve: does the comment state what the margin covers and when a dial can arrive after the grace?"
  - "The Merge danger section of _lym/landing/summary.md, read against the started key the diff adds to farmlisten.State: do the Door and Blast radius lines match what the diff changes and can break?"
---
