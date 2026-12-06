verdict: fixed

## Parent changes

## Fixes

- c8d568b6e adds `internal/loomcore/testmain_test.go`, a `TestMain` calling `os.Exit(tmuxkit.Main(m))` with no build tag, which fixes `TestTmuxIsolation_EveryTestPackageRunsThroughTmuxkitMain`; the package's tier0 tests pass with it, 36 of 36.
- 18a8e2c1b lowers the `internal/loomcli/decision.go` ratchet entry in `cmd/lym/filelength_test.go` from 2338 to 2314, the file's line count, which fixes `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet`; both tests pass at tier2.
