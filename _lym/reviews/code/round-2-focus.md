---
round: 2
focus:
  - "internal/gatecli/report.go (runReport, reportGroup, reportCmd's Long help) and its test: the decision record asks that a farm-first placement show in `lym gate report` as well as in a run record. Does the report show it, is what it counts or prints right for records with no placement or no choice, do the help and doc comments match it, does a test check it, and does the change description claim no more than the code does?"
  - "internal/gatecli/farmroute.go (notePlacement): does the placement trace let a reader tell a farm-first pick from one the weighed finishes decided?"
  - "internal/gatecli/run.go (the placeOn comment on execution) and every other help, doc or comment text listing the values of beam.gate_host: does each list include farm-first and agree with the code?"
  - "internal/hubgeom/beammodes.go (readFarmSetting) and internal/hubgeom/tasksetting.go (TaskSettingChain, primeOnlyChain): is every error path in readFarmSetting reachable, are failed reads still marked unread with a warning where they can happen, and does the doc comment match?"
---
