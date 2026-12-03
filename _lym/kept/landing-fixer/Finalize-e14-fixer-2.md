verdict: fixed

## Parent changes

## Fixes

- 5879710cf — `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet` failed because `main` shrank `internal/fabricengine/destroy.go` to 2986 lines and `internal/fabricengine/pushclassified.go` to 1098, under their ratchet entries of 3365 and 1172; the commit lowers both entries in `cmd/lym/filelength_test.go` to the current lengths, and the test passes in tier 2.
