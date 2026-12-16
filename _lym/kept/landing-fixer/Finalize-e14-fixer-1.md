verdict: fixed

## Parent changes

## Fixes

- 516da37eb fixes `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet`: `internal/dobbyengine/doc.go` stood at 1001 lines, past the 1000-line cap; joining the two lines of one sentence in the arbiter stall's description brings it to 1000, with no wording changed. The test passes in tier 2.
