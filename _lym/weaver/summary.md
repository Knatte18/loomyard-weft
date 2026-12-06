# Plan: autonomy module core — dispatch, run-post reroute, mail to the orch and reply relay

## Batches

- `01-autonomy-route-row`: done after 1 attempt(s)
  - Files changed outside its targets: none
  - Pattern departures: none
- `02-autonomy-tick-record`: done after 1 attempt(s)
  - Files changed outside its targets: `internal/autonomyengine/paths.go`, `internal/autonomyengine/testmain_test.go`, `internal/autonomyengine/tick_test.go`, `internal/dobbyengine/knockoff.go`, `internal/orchroute/runpost.go`
  - Pattern departures: none
- `03-creel-program-held-questions`: done after 1 attempt(s)
  - Files changed outside its targets: `internal/creelengine/awaitsreply_test.go`, `internal/creelengine/chase.go`
  - Pattern departures: none
- `04-creel-fallback-sweep`: done after 1 attempt(s)
  - Files changed outside its targets: `internal/creelengine/fallback.go`, `internal/creelengine/fallback_test.go`, `internal/creelengine/fold.go`, `internal/creelengine/journal.go`, `internal/creelengine/pool.go`
  - Pattern departures: none
- `06-run-post-reroute-callers`: done after 1 attempt(s)
  - Files changed outside its targets: `internal/adoptcli/check.go`, `internal/orchcli/pushnotifier_integration_test.go`
  - Pattern departures: none
- `07-autonomy-forward-file`: done after 1 attempt(s)
  - Files changed outside its targets: `internal/autonomyengine/export_test.go`, `internal/autonomyengine/forward.go`, `internal/autonomyengine/forward_test.go`, `internal/autonomyengine/item.go`
  - Pattern departures: none
- `09-autonomy-module`: done after 1 attempt(s)
  - Files changed outside its targets: `internal/autonomyengine/mailbox.go`, `internal/autonomyengine/module.go`, `internal/autonomyengine/module_test.go`, `internal/autonomyengine/relay.go`
  - Pattern departures: none
- `10-dobby-autonomy-wiring`: done after 1 attempt(s)
  - Files changed outside its targets: `internal/beamcli/dobbyautonomy.go`, `internal/beamcli/dobbynoticestamp_integration_test.go`, `internal/beamcli/dobbyreexec_unix_integration_test.go`, `internal/beamcli/export_test.go`, `internal/creelcli/cli.go`
  - Pattern departures: none
