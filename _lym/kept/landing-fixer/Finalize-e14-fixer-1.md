verdict: fixed

## Parent changes

## Fixes

- d81accc8d — `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet`: `internal/shuttleengine/run.go` had grown to 1981 lines, past its ratchet of 1978. Removed three lines, all comments or blank, with no code change: a repeated comment line at the carry-over condition in `Runner.start`, the added doc line on `CarriedInstructions`, and a blank line in `Runner.start`. The package doc and the `RunState.CarriedInstructions` field doc still state both facts. The test passes on tier 2, and `./internal/shuttleengine` passes on tier 0.
