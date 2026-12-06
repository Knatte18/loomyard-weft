verdict: fixed

## Parent changes

## Fixes

- `345befdff` fixes `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet`: `internal/shuttleengine/run.go` stood at 1982 lines, four past its ratchet entry of 1978. `startRetryable` moved into `internal/shuttleengine/startupsetup.go` beside `notStartedError`, with no change of behaviour, which brings `run.go` to 1975 lines; the ratchet entry in `cmd/lym/filelength_test.go` drops from 1978 to 1975, as the test asks once a file shrinks. The test passes in tier 2.
