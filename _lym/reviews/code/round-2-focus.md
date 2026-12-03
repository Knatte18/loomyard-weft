---
round: 2
focus:
  - "`missingToolSkip` in internal/gatecli/counters.go: does it match each wording the repository's tests use when skipping for a missing program, including `tmux not found on PATH`, `sh not found on PATH`, `tmux not found in PATH` (internal/reedcli/smoke_test.go), `no bash found on PATH` and the lookup-error form `not found in $PATH`, without matching skips for other reasons? Do its doc comment, internal/gatecli/doc.go and _lym/landing/summary.md describe the forms it matches?"
  - "The skip branch of `goJSONCounter` in internal/gatecli/counters.go: which output line is matched as the skip reason? Check a reason printed after more than `failureKeptLines` lines of output, and an earlier log line naming a program as not on PATH in a test that skips for another reason."
  - "`farmRerunCause` and `runFarm` in internal/gatecli/farmroute.go: what happens to a farm attempt that has a missing-program skip and also failing tests, a non-zero exit or a timeout? Do the farm's failures reach the failure report with the farm host, and do the doc comments and internal/gatecli/doc.go state the behaviour the code has?"
  - "`runGreenAware` and `report` in internal/gatecli/run.go: would a test in internal/gatecli, such as `TestGateTest_GreenRecordCarriesAndRecordsOnlyACleanLivePass` in test_integration_test.go, fail if a pass with a missing-program skip were recorded in the green record or carried by the next call?"
  - "`toolSkipLine` in internal/gatecli/farmroute.go and its call in `report`: is the printed text true for a passing run and for a failed run?"
  - "`mergeCopies` in internal/gatecli/copies.go: do the copies' tool skips reach the merged result and the printed report of a `--copies` call?"
---
