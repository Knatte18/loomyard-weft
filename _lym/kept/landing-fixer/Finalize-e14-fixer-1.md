verdict: fixed

## Parent changes

## Fixes

- a5bad7f9d — fixes `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet`: `internal/orchengine/watcher.go` was at 1445 lines, past its ratchet entry of 1440. The reload sequence (`startAutoReload` through `tickResuming`, plus `reloadStepName`) moves unchanged into the new `internal/orchengine/watcher_reload.go`, leaving `watcher.go` at 1221 lines, and its ratchet entry in `cmd/lym/filelength_test.go` drops to 1221. `go vet ./internal/orchengine` passes, and `lym gate test --tier 2 ./cmd/lym -- -run 'TestFileLength_'` passes with 9 of 9 tests.
