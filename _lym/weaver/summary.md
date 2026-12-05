# Plan: the pytest counter reads JUnit XML results, on this machine and from the farm

## Batches

- `01-pytest-tier-config`: done after 1 attempt(s)
  - Files changed outside its targets: `internal/fslink/linkcalls_enforcement_test.go`, `internal/gatecli/junit.go`, `internal/lymcwd/enforcement_test.go`
  - Pattern departures: none
- `03-results-file-seam`: done after 2 attempt(s)
  - Files changed outside its targets: `internal/gatecli/invocationresults.go`, `internal/gatecli/pytestcounter.go`
  - Pattern departures: none
- `05-farm-results-wire`: done after 1 attempt(s)
  - Files changed outside its targets: `internal/farmlisten/relay.go`, `internal/farmlisten/socket_integration_linux_test.go`, `internal/farmserve/connection.go`, `internal/farmserve/doc.go`, `internal/farmserve/results_test.go`, `internal/farmserve/runner.go`, `internal/farmserve/runner_integration_linux_test.go`, `internal/farmserve/runsession.go`, `internal/gateslot/farmlease.go`
  - Pattern departures: none
- `06-farm-results-send`: done after 1 attempt(s)
  - Files changed outside its targets: none
  - Pattern departures: none
- `08-farm-junit-attempt`: done after 1 attempt(s)
  - Files changed outside its targets: `internal/gatecli/farmresults.go`
  - Pattern departures: none
