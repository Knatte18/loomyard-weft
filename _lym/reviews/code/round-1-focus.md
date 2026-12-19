---
round: 1
focus:
  - "internal/gatecli/budget.go wholeSlowestTests and tierrun.go finishTierRun: does every record that report.go treats as a whole-tree run hold times from a whole run of each package it names? Trace what run.args and the PackageTimes fields measured and failed hold for farm runs, local reruns of farm-skipped tests, reruns, gate-added filter words, cached packages and timed-out or guard-killed runs, and whether the records of every such path carry slowest_tests when they should."
  - "internal/gatecli/report.go newestTests: does 'newest whole-tree run per package' hold for scope form all as the gate assigns it? Check which calls get that form, how a package whose newest run failed, or that no longer exists, is listed, and whether keying by package and tier alone, across hosts, agrees with the record's goal and with doc.go's statements about hosts."
  - "internal/gatecli/report.go tier_runs: can a goal reader get tier 1 and tier 2 wall and CPU seconds per host for a whole-tree timing from these rows alone? Check what WallSec and PackageCosts cover per kind of record (farm, partly carried, rerun, crashed, non go-json tier), which runs are listed or left out, and whether the help, doc.go and the field comments describe cpu_seconds accurately."
  - "internal/gatecli/report.go command Long help and doc.go: the last commit shortened the help to fit a byte cap. Check that no statement an operator needs was lost from both places, that what remains is accurate, and that the file header, function comment and doc.go agree with the code."
  - "internal/gatecli/report_test.go and budget_integration_test.go: do the added rows fail if each selection rule is removed (scope form all, guard step, ReusedFrom, the per-tier cap of 20, filter or cost-changing args, a failed package)? Were the changed tests, the integration-tagged one included, run in their tiers?"
  - "docs/research/bench-tier-times-neve-septim.md and docs/research/README.md: does the claim that finding 1 is acted on match what finding 1 asks for and what the report now gives?"
---

The diff adds one recorded field and two report lists. The open risk is mostly in which records qualify as whole-tree measurements.
