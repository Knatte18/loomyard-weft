Fixed: `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet`: lowered the ratchet entry for `internal/boardcli/cli.go` from 1514 to 1513 (committed).

`lym gate test --gate darn-guards` and `lym gate test --gate darn-write` both pass.
The `darn-write` run skipped tests for missing programs or host capabilities (first: `cargo` is not on PATH).
No failure left unfixed.
