verdict: fixed

## Parent changes

## Fixes

- 4d9ef3aa9 lowers the ratchet entry of `internal/boardengine/render.go` in `cmd/lym/filelength_test.go` from 1110 to 1106, the file's line count after the merge, which fixes `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet`; the test passes at tier 2.
