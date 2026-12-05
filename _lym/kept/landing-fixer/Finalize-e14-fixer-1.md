verdict: fixed

## Parent changes

## Fixes

- 52af5644b — `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet` failed on `internal/shedengine/run.go` at 1010 lines, past the 1000-line cap; the run loop's status-file write family (`persist`, `recordedVerdict`, `persistTransient`, `persistFailed`, `persistHalt`, `persistRouted`, `persistMarked`) moves unchanged to the new `internal/shedengine/persist.go`, leaving `run.go` at 844 lines. The guard passes at tier 2 and `internal/shedengine`'s tests pass at tier 0.
