Fixed `cmd/lym.TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet`:
lowered the ratchet entries in `cmd/lym/filelength_test.go` to the current line counts of
`internal/boardcli/cli.go` (1441), `internal/boardengine/render.go` (1044) and `internal/boardengine/store.go` (1135).

`lym gate test --gate darn-guards` and `lym gate test --gate darn-write` both pass on the committed tree.
No failure is left.
