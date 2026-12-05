verdict: fixed

## Parent changes

## Fixes

- `69b7ae364` — adds `shedadapters.TrackSessionUsage`, which sets a runner's session-end hook and launch estimate in one call, and uses it at the five wiring sites; `internal/battencli/wire.go` (1778) and `internal/loomcli/wiring.go` (1706) are back at their ratchet entries in `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet`.
- `2e4a45983` — moves `waitWhileCovered` from `internal/shuttleengine/run.go` into `accountroom.go` beside `waitWhileCoveredReporting`; `run.go` drops to 1978 lines and its ratchet entry is lowered from 1983 to 1978, so the same test passes.
