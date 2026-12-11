# Plan: Serve the strand broker from creel's daemon with detached host runners, and keep the daemon up while tenting is on

## Batches

- `01-reed-record-bound-panes`: done after 1 attempt(s)
  - Files changed outside its targets: `internal/reedengine/identity.go`
  - Pattern departures: none
- `03-shuttle-broker-entries`: done after 1 attempt(s)
  - Files changed outside its targets: `internal/shuttleengine/completionsignal_enforcement_test.go`, `internal/shuttleengine/tenter.go`
  - Pattern departures: none
- `04-creel-broker-verbs`: done after 1 attempt(s)
  - Files changed outside its targets: `internal/creelengine/broker.go`, `internal/creelengine/server_test.go`
  - Pattern departures: none
- `06-strandbroker-rules`: done after 1 attempt(s)
  - Files changed outside its targets: `internal/strandbroker/decide.go`, `internal/strandbroker/decide_test.go`, `internal/strandbroker/decidestart.go`, `internal/strandbroker/facts.go`, `internal/strandbroker/place.go`, `internal/strandbroker/refusal.go`, `internal/strandbroker/request.go`, `internal/strandbroker/rundir.go`, `internal/strandbroker/testmain_test.go`
  - Pattern departures: 6: strandbroker-rules: PATTERN-lym-files — the broker run directory lies under the per-user state directory, where no confined session can write, so a tent can neither swap a prompt nor forge a result.
- `07-strandbroker-handler`: done after 1 attempt(s)
  - Files changed outside its targets: `internal/creelcli/daemon.go`, `internal/strandbroker/facts.go`, `internal/strandbroker/handler.go`, `internal/strandbroker/handlereffects.go`, `internal/strandbroker/handlerfacts.go`
  - Pattern departures: 7: strandbroker-handler: PATTERN-lym-files — the broker run directory lies under the per-user state directory, where no confined session can write, so a tent can neither swap a prompt nor forge a result.
- `08-loom-broker-runner`: done after 1 attempt(s)
  - Files changed outside its targets: `internal/loomcli/brokerrun.go`, `internal/shuttleengine/promptengine_enforcement_test.go`, `internal/shuttleparity/producers_test.go`
  - Pattern departures: none
- `10-dobby-creel-restart`: done after 1 attempt(s)
  - Files changed outside its targets: none
  - Pattern departures: none
