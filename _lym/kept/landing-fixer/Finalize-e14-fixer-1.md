verdict: fixed

## Parent changes

## Fixes

- `6bb16c326` fixes `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet`: `internal/boardengine/store.go` had 1323 lines against its ratchet entry of 1322. The commit rewrites the two-line `"parked"` comment in the `UpsertPayloadKeys` doc as one line with the same meaning, so the file now has 1322 lines. The test passes in tier 2.
