# Plan: Keep landed run records

## Batches

- `01-kept-directory`: done after 1 attempt(s)
  - Files changed outside its targets: none
  - Pattern departures: none
- `02-landing-records`: done after 1 attempt(s)
  - Files changed outside its targets: `internal/landingshed/finalize_gate_test.go`, `internal/landingshed/fixerrun_test.go`, `internal/landingshed/seam_enforcement_test.go`, `internal/shedrun/landing.go`
  - Pattern departures: none
- `03-kept-parent-asks`: done after 1 attempt(s)
  - Files changed outside its targets: `internal/burlerengine/parentreview.go`, `internal/burlerengine/testmain_test.go`, `internal/fabricengine/builderbudget_test.go`
  - Pattern departures: none
- `05-merge-returns-sha`: done after 1 attempt(s)
  - Files changed outside its targets: `internal/gitrepo/blobread.go`, `internal/pullrequest/client.go`
  - Pattern departures: none
- `07-finalize-index-row`: done after 1 attempt(s)
  - Files changed outside its targets: `internal/landingshed/finalize_landingrecord_test.go`, `internal/landingshed/landingrecord.go`, `internal/loomcli/finalize_queue_integration_test.go`, `internal/loomcli/landingindexrow.go`
  - Pattern departures: none
- `09-report-landed`: done after 1 attempt(s)
  - Files changed outside its targets: `internal/reportcli/landed.go`, `internal/reportcli/landed_integration_test.go`, `internal/reportengine/landed.go`, `internal/reportengine/landed_test.go`, `internal/reportengine/seam_enforcement_test.go`
  - Pattern departures: none

## Integration suite triage

The plan-level verify failed once and passed on its rerun, so these identities are flaky:

- `github.com/Knatte18/loomyard/internal/gateslot.TestWaiters_DescribeEveryWaiterWhoseTicketIsHeld`
