## Batch 01-loomcli-rig, attempt 1

Cards 1-6 are done and the batch gate passed. internal/loomcli went from 39891 test lines and 322 top-level tests to 36722 and 256.
The before figures and one line per removed test are in .scratch/test-cut-loom-plan-ledger.md, whose other package sections are still empty.
Shared receivers, fakes and writers of loomcli's tests are in internal/loomcli/receivers_helper_test.go; newDriverReceiver is the one driver and resume builder.
The gate's comment lint refuses a sentence wrapped over two comment lines and a comment line of 120 characters or more; write one sentence per line.
For bulk call-site renames, gofmt -r with a rewrite rule over the package's test files works, followed by goimports -w.
Dropped assertions are recorded as Loosened-Check trailers in the card commits.
A stale test name, TestDriftDeps_RunWhereTheStepsDirResolves, sits in a keep reason in internal/loomcli/driftwiring_test.go and predates this batch.

Reads:
- `internal/loomcli/receivers_helper_test.go`: the shared receivers, fakes, status and config writers of loomcli's tests
- `.scratch/test-cut-loom-plan-ledger.md`: before figures per package and the removed-test lines
- `internal/loomcli/notifystamp_integration_test.go`: the pair-hub notice family flow and startNoticeOrch
