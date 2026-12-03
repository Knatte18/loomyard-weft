verdict: fixed

## Parent changes

## Fixes

- `43e7073ad` — fixed the build error the gate log names: the merge brought in two `sessionKind` calls with the old two-argument signature, at `internal/shuttleengine/claudeengine/claudeengine.go:223` and `internal/shuttleengine/claudeengine/command.go:485`. They now pass the row name the same way as the status-line call in each function: `spec.RowName` in `Prepare`, and `""` in the opened-session path. `go build ./cmd/lym` succeeds, and `lym gate test --tier 2 ./internal/shuttleengine/claudeengine` passed all 1155 tests with 0 failures.
