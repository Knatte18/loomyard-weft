# Plan: A tier run on the farm

## Batches

- `01-farmwire-run-protocol`: done after 1 attempt(s)
  - Files changed outside its targets: `internal/farmwire/mux.go`, `internal/farmwire/runwriter.go`
  - Pattern departures: none
- `02-gitrepo-tree-stream`: done after 1 attempt(s)
  - Files changed outside its targets: `internal/buildvcs/buildvcs.go`, `internal/gaterun/attempt.go`, `internal/gitrepo/treestream.go`
  - Pattern departures: none
- `05-farmserve-ram-root`: done after 1 attempt(s)
  - Files changed outside its targets: `cmd/lymfarm/main.go`, `internal/farmserve/ramroot.go`, `internal/farmserve/ramroot_linux.go`, `internal/farmserve/ramroot_other.go`, `internal/farmserve/serve.go`
  - Pattern departures: none
- `06-lymfarm-runner-mode`: done after 1 attempt(s)
  - Files changed outside its targets: `cmd/lymfarm/cloexec_unix.go`, `cmd/lymfarm/main.go`, `internal/farmlisten/accept.go`, `internal/farmlisten/relay.go`, `internal/farmlisten/relay_test.go`, `internal/farmlisten/run.go`, `internal/farmlisten/state.go`, `internal/farmserve/runner.go`
  - Pattern departures: none
- `07-farmserve-runs`: done after 1 attempt(s)
  - Files changed outside its targets: `internal/farmserve/connection.go`, `internal/farmserve/freespace.go`, `internal/farmserve/nofollow_unix.go`, `internal/farmserve/runner_integration_linux_test.go`, `internal/farmserve/runsession.go`, `internal/farmserve/scheduler.go`, `internal/farmserve/scheduler_test.go`, `internal/farmserve/serve.go`, `internal/farmserve/spool.go`, `internal/farmserve/unpack.go`
  - Pattern departures: none
- `09-farm-lease-socket`: done after 1 attempt(s)
  - Files changed outside its targets: `internal/farmlisten/accept.go`, `internal/farmlisten/drain.go`, `internal/farmlisten/socket.go`, `internal/farmlisten/socket_test.go`, `internal/gatecli/farm.go`, `internal/gatecli/farm_test.go`, `internal/gatecli/status.go`, `internal/gateslot/farmlease.go`
  - Pattern departures: none
- `10-gate-records-host`: done after 1 attempt(s)
  - Files changed outside its targets: `internal/gatecli/cli.go`, `internal/gatecli/farmattempt.go`, `internal/gatecli/farmattempt_test.go`, `internal/gatecli/redfirst.go`, `internal/gatecli/rungate.go`, `internal/gateslot/runlog.go`
  - Pattern departures: none
- `12-gatecli-farm-routing`: done after 1 attempt(s)
  - Files changed outside its targets: `internal/gatecli/farmroute.go`, `internal/gatecli/farmroute_test.go`, `internal/gatecli/pair.go`, `internal/gatecli/run.go`, `internal/lymdirs/dirs.go`
  - Pattern departures: none
- `13-gate-status-farm`: done after 1 attempt(s)
  - Files changed outside its targets: `internal/gatecli/farm.go`
  - Pattern departures: none
