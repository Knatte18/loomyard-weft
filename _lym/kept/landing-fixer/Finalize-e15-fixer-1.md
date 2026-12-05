verdict: fixed

## Parent changes

## Fixes

- `2e102ae34` — `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet`: `internal/landingshed/finalize.go` was 1717 lines, past its ratchet entry of 1716, because the task added a comment line for `beam.piecer` and `beam.piecer_timeout_min`. The `configChangeNotice` doc comment now names the never-named beam keys on one line, so the file is back to 1716 lines and the test passes in tier 2.
