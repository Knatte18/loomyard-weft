---
round: 2
focus:
  - "In internal/gatecli/tierrun.go (finishTierRun) and wholeSlowestTests in internal/gatecli/budget.go: for which tier runs is slowest_tests recorded? Settle it for a call with held //lym:only tests, a call with a filter or cost word after --, a guard step and a run that skips watched tests, and compare with addMeasurement in internal/gatecli/ratchet.go and the docs in internal/gateslot/runlog.go, internal/gatecli/countersdoc.go and the change description."
  - "In the same path: is a package with a test skipped for a missing tool or capability (counter.ToolSkips()) recorded as run whole, and can such a record replace an older complete list in the report built in internal/gatecli/report.go? Check that the package times used elsewhere in the tier result are unaffected."
---
