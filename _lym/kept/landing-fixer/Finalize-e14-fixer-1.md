verdict: fixed

## Parent changes

## Fixes

- 2756b1832 — `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet` failed because `internal/loomcli/wiring.go` shrank to 1663 lines, under its ratchet entry of 1666; the commit lowers the entry in `cmd/lym/filelength_test.go` to 1663, and the test passes in tier 2.
