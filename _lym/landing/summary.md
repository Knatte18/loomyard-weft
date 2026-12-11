# Refuse lym claude on unreadable tenting; keep Go notices to Go hubs

`lym claude login` and `run` no longer start a session outside tenter when the shuttle config fails to load.
They refuse, with an error naming the way forward.
Before, they warned and started unconfined,
so a worktree or local file that the load rejects could turn confinement off although the hub's default layer had it on.

`lym gate test` and `lym gate red-first` already refused on such a load failure, and their behaviour is unchanged.
The error they share with `lym claude` now comes from `shuttleengine.TentingUnreadable`.

On a hub whose language row does not take Go's extras, a tier run no longer prints the `-trimpath` line or the started line.
The `-trimpath` line also stays out of the tier's log.
Before, a TypeScript hub was told to locate its repository through `go.mod` and that it had started 0 test binaries.

## Design decisions

- `lym claude` refuses on any failed load, whatever the hub's default layer says, as `CodeRunConfinement` does.
  The switch may be on however an upper layer fails.
- With the switch readable and on but no tenter to run, `lym claude` still warns and starts without tenter.
- Both Go notices follow the language row's Go extras (`goExtrasByKind`).
  Every hub's tiers still get `-trimpath` in `GOFLAGS`.
- `hardenLiveRun` tells a refused call by the absence of a started line.
  On a non-Go hub, a call that ran tiers and then halted with an ok-false envelope now reads as refused too.

## To check by hand

- `lym claude` now refuses even when the hub's default layer leaves `shuttle.tenting` off
  and only an upper config file is broken (`operatorLaunchInTenter`, `internal/claudecli/machine.go`).
  Such a session used to start after a warning.
- Go hubs keeping their started lines depends on `runTest` setting `goNotices` from the config (`internal/gatecli/run.go`).
  Integration tests cover both notices on a Go hub:
  `TestGateTest_UnsetDirFollowsTheAnchor` asserts the started lines, and existing tests assert the `-trimpath` line.

## Merge danger

**Door:** two-way
**Blast radius:** cli
