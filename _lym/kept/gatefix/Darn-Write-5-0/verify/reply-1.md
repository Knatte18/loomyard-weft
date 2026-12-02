Fixed every line the report lists, in one commit (`fix: break account usage comments at sentence boundaries under the line limit`).

- Over-long comment lines in `internal/lymdirs/dirs.go`, `internal/shuttleengine/accountkeeper.go` and the `claudeengine` files `accountrow_test.go`, `accountstore.go`, `command_test.go`, `doc.go`, `machineusage.go`, `sessionledger.go` and `statusline.go` are split into shorter sentences.
- Wrapped breaks in `accountverbs.go`, `claudeengine.go`, `doc.go`, `machineusage.go`, `sessionledger.go`, `sessionledger_test.go` and `statusline.go` are rewritten as one sentence per line.

`lym gate test --gate darn-write` passed: tier1 2778 passed, 0 failed; guard tier0 161 passed, 0 failed.

Nothing left unfixed.
