Fixed `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet`:
lowered the ratchet entries in `cmd/lym/filelength_test.go` to the files' current lengths,
`internal/beamcli/dobbydeps.go` to 1045 and `internal/orchcli/start.go` to 1014.
It is committed as a `fix:` commit.

`lym gate test --gate darn-guards` and `lym gate test --gate darn-write` both report no failures.

Left: nothing.
