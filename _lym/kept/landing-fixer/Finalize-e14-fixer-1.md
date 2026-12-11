verdict: fixed

## Parent changes

## Fixes

- `df51ebc37` — `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet` failed because `internal/beamcli/dobbydeps.go` had 1330 lines against its limit of 1329, after the `FrictionReflect` wiring added a line. The `StatusExists` closure now fits on one line, the style the file already uses for one-statement closures. That leaves the file at 1328 lines, and its limit in `cmd/lym/filelength_test.go` drops to 1328 because the test requires the limit to match the file when the file shrinks. The test passes in tier 2.
