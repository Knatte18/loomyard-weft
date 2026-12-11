verdict: fixed

## Parent changes

## Fixes

- `dd0ae4d96` fixes `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet`: `internal/battencli/dobbyreads.go` had grown to 1010 lines, past the 1000-line cap, so `DobbyViewReader` and its methods move unchanged into a new file, `internal/battencli/dobbyviewreader.go`, which leaves `dobbyreads.go` at 861 lines; the test passes through the tier-2 gate.
