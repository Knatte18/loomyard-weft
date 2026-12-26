Fixed `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet`, in commit 6404a4a3c.

- `internal/loomcli/wiring.go` was 1409 lines against a ratchet entry of 1407.
- I moved `startRunPusher` unchanged into `internal/loomcli/pusher.go`, and lowered the entry in `cmd/lym/filelength_test.go` to the new count, 1396.

`lym gate test --gate darn-guards`, `lym gate test --gate darn-write`, the file-length test run on its own and `lym loom lint-comments` all pass.
Nothing is left unfixed.

The commit message carries a `Loosened-Check: none` line that was not needed: the entry was tightened, and no check was loosened.
