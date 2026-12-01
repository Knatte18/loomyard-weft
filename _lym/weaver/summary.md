# Plan: Fabric core: anchors, records store, commit, trailers and index move to the core; import guards, PATTERN close-out and remeasure

## Batches

- `01-trailer-and-correspondence-rules`: done after 1 attempt(s)
  - Files changed outside its targets: `internal/fabriccore/trailer.go`
  - Pattern departures: none
- `02-commit-flow`: done after 1 attempt(s)
  - Files changed outside its targets: `internal/fabriccore/commit.go`, `internal/fabricengine/commit.go`, `internal/fabricengine/export_test.go`
  - Pattern departures: none
- `03-anchor-rules`: done after 1 attempt(s)
  - Files changed outside its targets: none
  - Pattern departures: none
- `04-anchor-change-flow`: done after 1 attempt(s)
  - Files changed outside its targets: `internal/fabriccore/anchorchange.go`, `internal/fabricengine/anchorchange.go`, `internal/fabricengine/anchorchange_integration_test.go`
  - Pattern departures: none
- `05-records-layout-rules`: done after 1 attempt(s)
  - Files changed outside its targets: `internal/fabriccore/recordslayout.go`, `internal/fabricengine/recordsprobe.go`
  - Pattern departures: none
- `06-records-reads-rules`: done after 1 attempt(s)
  - Files changed outside its targets: `internal/fabricengine/archive_integration_test.go`, `internal/fabricengine/remove_localmode_integration_test.go`
  - Pattern departures: none
- `07-above-fabric-test-imports`: done after 1 attempt(s)
  - Files changed outside its targets: `internal/fabricengine/pushclasses_integration_test.go`
  - Pattern departures: none
- `09-import-guards`: done after 1 attempt(s)
  - Files changed outside its targets: `internal/fabriccore/imports_enforcement_test.go`, `internal/testkit/scankit/scankit.go`
  - Pattern departures: none
