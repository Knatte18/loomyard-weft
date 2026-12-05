verdict: fixed

## Parent changes

## Fixes

- 555e20c9b — `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet` failed because `internal/landingshed/finalize.go` held 1719 lines against its ratchet entry of 1716; the unnamed beam keys slice in `configChangeNotice` goes back to one line, bringing the file to 1716, and the test passes in tier 2.
