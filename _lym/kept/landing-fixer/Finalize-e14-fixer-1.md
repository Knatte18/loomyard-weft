verdict: fixed

## Parent changes

## Fixes

- 0ee2d09f9 — `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet` failed because `internal/loomcli/landingdeps.go` shrank to 1328 lines, under its ratchet entry of 1329; the commit lowers the entry to 1328, and the test passes in tier 2.
