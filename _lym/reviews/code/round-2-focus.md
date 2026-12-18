---
round: 2
focus:
  - "In internal/gatecli/farmroute.go runSkippedHere, check whether SkippedRerun Tests and Binaries count the cost a local run of moved tests spent when the binary is killed by a timeout or the gate's guard, or when a moved test skips again. Binaries is len(again.record.Launches) and goJSONCounter.Launches (internal/gatecli/counters.go) leaves out a package that never closed. Tests is Passed plus Failed, which leaves out a test that started and then skipped or never ended."
  - "In the same function, check whether a package the local run reported as (cached) can record Tests of 1 or more with Binaries 0, since observePackage marks it noBinary while its replayed pass events count in Passed."
  - "Check that the `lym gate report` help text (internal/gatecli/report.go) and the change description in _lym/landing/summary.md agree on which places name skipped_rerun_tests and skipped_rerun_binaries."
---
