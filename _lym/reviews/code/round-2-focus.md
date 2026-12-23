---
round: 2
focus:
  - "`runFarm` in `cmd/lym/farm.go`, with `ModeArgs` in `lymnet/farmserve/modes.go`: do bare `lym farm`, `lym farm watch`, `lym farm watch -window` and an unknown mode word each reach the intended outcome without a panic?"
  - "The change description `_lym/landing/summary.md`, sections `## Merge danger` and `## Design decisions`: does what it says about reverting match what a farm machine that ran the new Windows script keeps, given `WindowsSetupRevision` and `staleSetupReason` in `lymnet/peerengine/start.go`?"
  - "`WatchLines` in `lymnet/farmserve/peerruns.go` and the section on watching what a machine runs for its peers in `docs/gate-farm.md`: is each operator-facing sentence true on a farm whose peer setup script has not run, and on one whose farm-user status directory is missing?"
  - "The list of what the peers directory holds in `pattern/PATTERN-lym-files.md`, and the comments on `FarmStatusRecordName` in `internal/lymdirs/dirs.go`, on `FarmWatchMode` in `lymnet/peerengine/sshwords.go` and at the top of `cmd/lym/farmwatch.go`: does each agree with what the code now writes and shows?"
---
