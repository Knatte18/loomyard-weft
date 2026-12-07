verdict: fixed

## Parent changes

## Fixes

- 48c98b5c5 — `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet` failed because `internal/landingshed/finalize.go` held 1717 lines, past its ratchet entry of 1716; two sentences of the `configChangeNotice` doc comment are joined into one with the same meaning, bringing the file back to 1716 lines, and the test passes in tier 2.
