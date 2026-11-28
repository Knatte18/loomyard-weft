---
round: 2
entries:
  - key: contract-test-no-recording-compare
    status: closed
    finding: F28
    reason: "beb457e72: contract_test.go compares per-kind report field names, nested tile keys included, with the recording and requires name, enabled and priority on real and recorded kscreen outputs"
  - key: recorded-exec-handwritten-failure
    status: closed
    finding: F29
    reason: "4254ace2d: runner_test.go replaces stateErr with hangState, which returns ctx.Err() under a 20ms callTimeout, and the row asserts context.DeadlineExceeded with both substring checks"
  - key: window-test-raw-getwd
    status: closed
    finding: F30
    reason: "1e7454c57: reedcli/window_test.go calls lymcwd.Getwd, imports lymcwd and drops the os import"
---
