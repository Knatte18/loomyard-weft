verdict: fixed

## Parent changes

## Fixes

- b4be80471 fixed the tier2 test import cycle: `internal/fabriccli/anchordeps.go` imported `creelcli`, and the tests of `creelcli` and `orchroute` reach `fabriccli` through `hubforge`, so neither test binary built. `fabriccli` now takes the daemon start through `InstallHubDaemonStarter`, which `cmd/lym/main.go` fills with `creelcli.StartHubDaemon` beside `InstallRequiredSeams`; until it is installed the start fails with a way forward.
- 4ae67410f fixed `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet`: the task's creel import put `internal/orchcli/start.go` at 1044 lines, one past its ratchet entry of 1043; folding the doc comment of `relayStarter` brings it back to 1043 with no change in behaviour.
