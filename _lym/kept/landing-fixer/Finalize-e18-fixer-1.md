verdict: fixed

## Parent changes

## Fixes

- 92a578f09 tenting: adds `internal/tenting/testmain_test.go` with a TestMain calling `os.Exit(tmuxkit.Main(m))` and no build tag, fixing TestTmuxIsolation_EveryTestPackageRunsThroughTmuxkitMain.
- 68986ca02 gatecli: moves the once-per-call confinement resolution into `testRequest.resolveConfinement` in `tenting.go`, called from `run.go` and `redfirst.go`; `internal/gatecli/run.go` drops from 1002 to 1000 lines, fixing its part of TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet.
- 7bf2cc2ee shuttleengine: moves `validateSendText` unchanged from `run.go` to the new `sendtext.go`; `internal/shuttleengine/run.go` drops from 1977 to 1966 lines, and its ratchet entry in `cmd/lym/filelength_test.go` is lowered to 1966 as the test requires, fixing the rest of TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet.
