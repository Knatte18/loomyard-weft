verdict: fixed

## Parent changes

## Fixes

- `6cdf22249` moves `thisMachineNames` and `machineLandings` from `internal/beamcli/dobbydeps.go` to the new `internal/beamcli/dobbylandings.go`, so `dobbydeps.go` drops from 1595 to 1573 lines, and lowers its ratchet entry to 1573; this fixes the ratchet failure of `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet`.
- `8fae32cd8` moves `beamOwnedElsewhere` from `internal/dobbyengine/loop.go` to `internal/dobbyengine/handover.go`, beside its sole caller `probeOwner`, so `loop.go` drops from 1004 to 984 lines, under the 1000-line cap; this fixes the cap failure of the same test.
