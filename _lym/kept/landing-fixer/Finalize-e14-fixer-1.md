verdict: fixed

## Parent changes

## Fixes

- 95f6e3227 fixes `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet`: `internal/shuttleengine/run.go` was 2023 lines, past its ratchet entry of 1989. `waitForLaunchClearance` and `waitWhileCoveredReporting` move unchanged into `internal/shuttleengine/accountroom.go`, which brings `run.go` to 1983 lines, and the ratchet entry drops to 1983. Tier 2 on `./cmd/lym` and `./internal/shuttleengine` passes.
