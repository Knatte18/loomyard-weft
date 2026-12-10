verdict: fixed

## Parent changes

## Fixes

- `16c4d8a8d` — `internal/battencli/wire.go` was 1779 lines against its 1778-line ratchet entry; dropped the `dobbyReading` doc sentence "Any other read error is returned.", which the error result already states.
- `bf806a1a1` — `internal/beamcli/dobbydeps.go` was 1337 lines against its 1336-line ratchet entry; moved the beam's recorded-pull-request reading into `beamPullRequestRecorded` in `internal/beamcli/dobbybeamland.go`, which holds the landing seams, and lowered the ratchet entry to the file's new 1334 lines. `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet` passes in tier 2, and the `beamcli` and `battencli` tests pass in tier 0.
