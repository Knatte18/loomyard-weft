# Plan: Hub view Board and Cost layouts, retiring the board server

## Batches

- `01-board-view-fields`: done after 1 attempt(s)
  - Files changed outside its targets: `internal/boardengine/view.go`, `internal/reportengine/cost.go`, `internal/reportengine/costdays.go`
  - Pattern departures: none
  - Signature changes: plan:internal/reportengine#liveRuns: func liveRuns(src Sources, live []string) ([]liveRun, []Finding, error) -> func liveRuns(src Sources, live []string) ([]liveRun, []Finding, error) (unchanged signature; it returns one liveRun per slug of live, in order, with empty usage for a slug without a branch or run record)
- `02-hub-board-config`: done after 1 attempt(s)
  - Files changed outside its targets: `internal/hubboard/foreignhub.go`, `internal/hubboard/layoutseams.go`
  - Pattern departures: none
- `03-board-panel`: done after 1 attempt(s)
  - Files changed outside its targets: `internal/hubview/boardpanel.go`
  - Pattern departures: none
- `04-board-writes`: done after 1 attempt(s)
  - Files changed outside its targets: `internal/hubview/boardforms.go`, `internal/hubview/boardpanel.go`, `internal/hubview/boardwrite.go`, `internal/hubview/pages.go`, `internal/testkit/formkit/formkit.go`
  - Pattern departures: none
- `05-open-at-a-layout`: done after 1 attempt(s)
  - Files changed outside its targets: `internal/hubview/pages.go`, `internal/reportengine/costruns.go`
  - Pattern departures: none
- `06-retire-board-server`: done after 3 attempt(s)
  - Files changed outside its targets: `internal/boardcli/serve_linux_integration_test.go`, `internal/boardcli/serveopen.go`
  - Pattern departures: none
- `07-board-html-file-mode`: done after 1 attempt(s)
  - Files changed outside its targets: none
  - Pattern departures: none
- `12-cost-day-and-live-panels`: done after 1 attempt(s)
  - Files changed outside its targets: `internal/hubview/cost.go`, `internal/viewcli/costs.go`
  - Pattern departures: none
- `13-cost-run-panels`: done after 1 attempt(s)
  - Files changed outside its targets: `internal/hubview/cost_test.go`, `internal/hubview/costruns.go`, `internal/viewcli/costs.go`
  - Pattern departures: none
- `14-spec-and-study`: done after 1 attempt(s)
  - Files changed outside its targets: none
  - Pattern departures: none

## Integration suite triage

The plan-level verify failed once and passed on its rerun, so these identities are flaky:

- `github.com/Knatte18/loomyard/internal/loomcli`
