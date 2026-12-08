verdict: fixed

## Parent changes

## Fixes

- `755382c13` moves `DobbyParents` out of `internal/battencli/dobbyreads.go` into the new `internal/battencli/dobbyparents.go`. `dobbyreads.go` drops from 1015 lines to 955, under the 1000-line cap that `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet` enforces.
- `7a0634452` moves `resolveModel` and `runnerAgentShuttle` out of `internal/beamcli/dobbydeps.go` into `internal/beamcli/dobbyagents.go`, which already held `StartNamed`. `dobbydeps.go` drops from 1405 lines to 1341, and its ratchet entry goes from 1402 to 1341.
- `c1a1842cd` moves `DriveLock` and `DriveVerb` out of `internal/sheddriver/drive.go` into the new `internal/sheddriver/driveverb.go`. `drive.go` drops from 1215 lines to 1148, and its ratchet entry goes from 1208 to 1148.
