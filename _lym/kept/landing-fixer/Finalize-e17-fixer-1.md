verdict: fixed

## Parent changes

## Fixes

- `fa1ee6c9a` fixes `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet`. `internal/gatecli/doc.go` (1046 lines), `internal/gatecli/tierrun.go` (1147) and `internal/gateslot/runlog.go` (1097) had grown past their ratchet entries. `doc.go` drops sentences the package doc already states elsewhere: the farm section's summary-line and failure-report host lines, which the Counters and Failure report sections carry, and five other repeats. It also names a PATH skip in one line, since the counter's `missingToolSkip` doc lists the wordings. `buildRoot` moves to `run.go`, its only caller's file, and `TimeoutKeyName` moves to `keynames.go`. The files now hold 1035, 1138 and 1089 lines, and the ratchet entries of `tierrun.go` and `runlog.go` drop to those counts. `lym gate test --tier 2 ./cmd/lym -- -run '^TestFileLength'` passes, and `go build` and `go vet` of `./internal/gatecli` and `./internal/gateslot` are clean.
