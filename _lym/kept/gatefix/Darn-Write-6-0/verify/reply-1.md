Fixed `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet` in commit f3fa9f3a1 by lowering the four stale ratchet entries in `cmd/lym/filelength_test.go` to the current line counts:

- `internal/beamcli/dobbydeps.go`: 1241
- `internal/loomcli/wiring.go`: 1655
- `internal/shedadapters/bouncer.go`: 2272
- `internal/sheddriver/drive.go`: 1139

`lym gate test --gate darn-guards` and `lym gate test --gate darn-write` both pass after the commit.
No listed failure is left.
