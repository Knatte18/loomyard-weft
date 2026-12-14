# Plan: sign a release at a production deploy and install a verified release on a receiving machine

## Batches

- `01-release-dir-names`: done after 1 attempt(s)
  - Files changed outside its targets: `tools/deploy/main.go`
  - Pattern departures: none
- `02-release-manifest`: done after 1 attempt(s)
  - Files changed outside its targets: `internal/lymrelease/manifest_test.go`, `internal/lymrelease/release.go`, `internal/lymrelease/release_test.go`, `internal/lymrelease/tree.go`, `internal/lymrelease/tree_test.go`
  - Pattern departures: none
- `03-release-keys`: done after 1 attempt(s)
  - Files changed outside its targets: `internal/lymrelease/key.go`, `internal/lymrelease/pin.go`, `internal/lymrelease/trust_test.go`
  - Pattern departures: none
- `04-plugin-mirror`: done after 1 attempt(s)
  - Files changed outside its targets: `internal/lymrelease/holds_test.go`, `internal/lymrelease/mirror_test.go`, `internal/lymrelease/plugintar.go`
  - Pattern departures: none
- `05-machine-release-verbs`: done after 1 attempt(s)
  - Files changed outside its targets: `internal/machinecli/cli.go`, `internal/machinecli/release.go`, `internal/machinecli/release_test.go`
  - Pattern departures: none
- `06-quarry-probe`: done after 1 attempt(s)
  - Files changed outside its targets: `internal/quarrycli/probe.go`
  - Pattern departures: none
- `07-release-frames`: done after 1 attempt(s)
  - Files changed outside its targets: `internal/lymrelease/decide.go`, `internal/lymrelease/holds.go`, `internal/lymrelease/holds_test.go`, `internal/lymrelease/install.go`, `internal/lymrelease/install_test.go`, `internal/lymrelease/runprobe.go`
  - Pattern departures: none
- `09-listener-release`: done after 1 attempt(s)
  - Files changed outside its targets: `internal/farmlisten/accept.go`, `internal/farmlisten/release.go`, `internal/farmlisten/release_probe_test.go`, `internal/farmlisten/release_test.go`
  - Pattern departures: none
- `10-replacing-start`: done after 1 attempt(s)
  - Files changed outside its targets: `internal/farmcore/listener.go`, `internal/gatecli/farm.go`, `internal/gatecli/farmrun_integration_linux_test.go`
  - Pattern departures: none
- `12-signed-deploy`: done after 1 attempt(s)
  - Files changed outside its targets: `tools/deploy/main.go`, `tools/deploy/release.go`
  - Pattern departures: none

## Integration suite triage

The plan-level verify failed once and passed on its rerun, so these identities are flaky:

- `github.com/Knatte18/loomyard/internal/testcover.TestRunAlone/MemoryCapped`
