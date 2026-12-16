Fixed both `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet` failures:

- `internal/beamcli/dobbydeps.go`: lowered its ratchet entry in `cmd/lym/filelength_test.go` from 1267 to 1266.
- `internal/dobbyengine/doc.go`: merged lines to get from 1002 to 1000 lines, with the same content except that the Told-geometry sentence is shortened. Comment lines pass `lym loom lint-comments`.

`lym gate test --gate darn-guards` and `lym gate test --gate darn-write` both passed after the first commit. The comment-line fix came after those runs and was checked with `lym loom lint-comments` only. Nothing was left unfixed.
