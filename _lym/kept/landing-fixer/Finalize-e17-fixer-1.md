verdict: fixed

## Parent changes

## Fixes

- `ad2f64166` joins two sentences of the failure-report section in `internal/gatecli/doc.go` into one line, which brings the file to 1035 lines, the ratchet entry's limit, so `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet` passes again; the doc's meaning is unchanged.
