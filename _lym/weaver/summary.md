# Plan: lym peer start, sshd's keys command, root steps run once and the restart after a reboot

## Batches

- `01-parked-ports-by-boot`: done after 1 attempt(s)
  - Files changed outside its targets: `lymnet/peerengine/peerengine_test.go`, `lymnet/peerengine/setuprecord.go`
  - Pattern departures: none
- `02-policy-public-keys`: done after 1 attempt(s)
  - Files changed outside its targets: `lymnet/farmserve/modes.go`, `lymnet/peerengine/policy.go`, `lymnet/peerengine/setup_integration_test.go`
  - Pattern departures: none
- `04-root-step-scripts`: done after 2 attempt(s)
  - Files changed outside its targets: `lymnet/peerengine/peerengine_test.go`, `lymnet/peerengine/record.go`, `lymnet/peerengine/setup.go`, `lymnet/peerengine/windowssetup.go`, `lymnet/testkit/farmstart/sshdinit_linux.go`
  - Pattern departures: none
- `05-held-forward-under-sshd`: done after 1 attempt(s)
  - Files changed outside its targets: `lymnet/farmserve/entry.go`
  - Pattern departures: none
- `07-peer-service-mode`: done after 1 attempt(s)
  - Files changed outside its targets: `lymnet/farmserve/peerservice.go`, `lymnet/farmserve/peerservice_test.go`
  - Pattern departures: none
- `08-farm-process-units`: done after 1 attempt(s)
  - Files changed outside its targets: `lymnet/farmserve/units.go`, `lymnet/farmserve/units_test.go`, `lymnet/farmserve/unitstarts.go`, `lymnet/testkit/farmkit/systemd.go`
  - Pattern departures: none
- `09-start-engine`: done after 2 attempt(s)
  - Files changed outside its targets: `lymnet/peerengine/setup.go`, `lymnet/peerengine/start.go`, `lymnet/peerengine/start_test.go`
  - Pattern departures: none
  - Signature changes: lymnet/peerengine#LackingRootSteps: func LackingRootSteps(dirs Dirs, record Record, wsl bool) ([]RootStep, error) -> func LackingRootSteps(dirs Dirs, record Record, distro string) ([]RootStep, error) (the Windows step's command is the distribution's \\wsl.localhost path, which needs the distro name; an empty distro means no WSL)
- `10-peer-start-verb`: done after 1 attempt(s)
  - Files changed outside its targets: `internal/peercli/cli_test.go`, `internal/peercli/list.go`, `internal/peercli/start.go`, `internal/peercli/start_test.go`, `internal/peercli/verbs.go`
  - Pattern departures: none
- `12-machine-start-units`: done after 1 attempt(s)
  - Files changed outside its targets: `internal/machinecli/cli.go`, `internal/machinecli/farmserver.go`, `internal/machinecli/start_test.go`
  - Pattern departures: none
- `13-hub-drops-windows-script`: done after 1 attempt(s)
  - Files changed outside its targets: `internal/gatecli/farmlacking.go`, `internal/gatecli/farmssh.go`, `internal/gatecli/pair.go`
  - Pattern departures: none
  - Signature changes: internal/gatecli#writeFarmMachineSetup: func writeFarmMachineSetup(stateDir, hubPath string, target sshTarget, destination string, packages []string) error -> func writeFarmMachineSetup(stateDir, hubPath string, target sshTarget, destination string, packages []string) error (built as declared; listed only because the old signature returned a script path and packages)
- `14-way-forwards-name-peer-start`: done after 1 attempt(s)
  - Files changed outside its targets: `internal/gatecli/farmssh.go`, `lymnet/testkit/farmkit/peers.go`
  - Pattern departures: none
- `15-farm-docs`: done after 1 attempt(s)
  - Files changed outside its targets: none
  - Pattern departures: none

## Verify gate fixes

- Fixer 1 on rung 1, ending done, was given:

```
Weaver hands this failure to a verify fixer, which fixes it and commits; Weaver then runs the verify again.
Verify gate failed (evaluation 1; the session may be re-prompted 2 time(s)).
Failing identities:
- github.com/Knatte18/loomyard/cmd/lym.TestCLIForm_EveryCommand (test)
    cmd/lym/clitree_test.go:415: lym machine start: Long is 2080 bytes; the cap is 2000, so move the long page into the package doc
Full log: /home/knatte/Code/loomyard-LYMHUB/peer-start-root-steps/.lym/verify/verify-15.log
Cards whose commits touched a failing package: 07-peer-service-mode
```

- `35966fa9c0d3a4881d5067f69c2bfe9996043e90` fix: shorten the machine start help to fit the Long cap
