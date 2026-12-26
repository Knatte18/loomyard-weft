Fixed the one listed failure, `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet`:
lowered the ratchet entry of `internal/planparser/validate.go` in `cmd/lym/filelength_test.go` from 1404 to 1402, the file's current length (commit `fix: lower the file-length ratchet entry ...`).

`lym gate test --gate darn-guards` and `lym gate test --gate darn-write` both passed after the fix.
Nothing was left unfixed.
