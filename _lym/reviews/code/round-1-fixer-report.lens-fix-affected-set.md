No findings.

F1: `takeBatchEntries` and `takeBatch` have no caller outside `finalize_batch.go` and its test.
F4: no other row in `finalize_batch_test.go` builds the removed flags.
F2, F3, F5: single sites.
Tool calls: one `grep` across `internal` for `takeBatchEntries`, `takeBatch(`, `cancelErr(` and the removed flags.
Throwaway repositories: none.
