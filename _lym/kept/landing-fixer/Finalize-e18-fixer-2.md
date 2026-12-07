verdict: fixed

## Parent changes

## Fixes

- `d12d84044` fixed `TestOverview_RealFilePassesCheck` in `internal/pattern`: the `PATTERN-pair-remote` entry in `PATTERN.md` had a 387-character rule text, which is over the 280 cap. It is reworded to 280 characters and keeps every rule, including the pusher's Bolt-hold yield and its branch rescue. The `internal/pattern` tier2 run passes (70 of 70).
- `5caa935ee` fixed `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet` in `cmd/lym`: `internal/loomcli/landingdeps.go` was 1400 lines, over its ratchet entry of 1394. `parentAheadByOwed`, `parentPushState` and `parentFailedPushWayForward` move unchanged to `internal/loomcli/landingparentpush.go`, which leaves `landingdeps.go` at 1329 lines, and the ratchet entry is lowered to 1329. In the tier2 run of `cmd/lym` and `internal/loomcli`, that test passes. Of the 2822 tests in that run, the one that fails is `TestTestOnlyCode_EveryProductionFunctionIsReachableFromAMain`. It flags six functions in `internal/stopclass`, `internal/driftengine` and `internal/loomengine`. The task branch changes none of those packages, and the landing gate's log does not list that test.
