verdict: fixed

## Parent changes

## Fixes

- `cd28c902f` fixes `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet`: the store verb payload declarations move from `internal/boardcli/cli.go` to `internal/boardcli/payload.go`, and `pullBolt` and `dobbyActor` move from `internal/beamcli/dobbydeps.go` to the new `internal/beamcli/dobbybolt.go`. The ratchet entries are lowered to the new counts, 1599 and 1598 lines. No check was loosened.
