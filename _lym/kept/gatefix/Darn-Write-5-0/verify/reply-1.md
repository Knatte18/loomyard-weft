Fixed: `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet` — lowered the ratchet entry for `internal/orchcli/start.go` in `cmd/lym/filelength_test.go` from 1029 to 1017, committed as a `fix:` commit.

`lym gate test --gate darn-guards` and `lym gate test --gate darn-write` both report no failures.

Left: nothing.
