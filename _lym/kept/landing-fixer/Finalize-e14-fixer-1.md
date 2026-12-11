verdict: fixed

## Parent changes

## Fixes

- 7d381c8fe — `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet` failed because `internal/loomcli/landingdeps.go` had grown to 1323 lines, past its ratchet entry of 1317. `landingPushRetryPauses` and `pushRidingOutBusyLock` moved unchanged to `internal/loomcli/pushlockwait.go`, the file that keeps the busy-push-lock wait record. That brings `landingdeps.go` down to 1294 lines, and its ratchet entry in `cmd/lym/filelength_test.go` drops to 1294. No assertion or limit was loosened.
