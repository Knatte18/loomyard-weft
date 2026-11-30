# Plan: board viewer, its server and the VS Code keys

## Batches

- `01-board-view-projection`: done after 1 attempt(s)
  - Files changed outside its targets: `internal/boardengine/expected.go`, `internal/boardengine/expected_test.go`, `internal/boardengine/view_test.go`
  - Pattern departures: none
- `04-board-server-routes`: done after 1 attempt(s)
  - Files changed outside its targets: `internal/boardserve/run.go`, `internal/boardserve/server.go`, `internal/boardserve/statefile.go`, `internal/boardserve/write.go`
  - Pattern departures: none
- `06-board-serve-open-verbs`: done after 1 attempt(s)
  - Files changed outside its targets: `internal/boardcli/open.go`, `internal/vscode/config.go`, `internal/vscode/config_test.go`, `internal/vscode/keybindings.go`
  - Pattern departures: 6: board: lym board open and lym board serve: PATTERN-test-speed — TestBoardServeScenario leaves out the second `board serve` run beside a live server, which would wait out the production lock wait; a tier0 TestWriteServeExit pins its running envelope instead.
- `08-workspace-content-seam`: done after 1 attempt(s)
  - Files changed outside its targets: `internal/fabricengine/hubworkspace.go`, `internal/fabricengine/hubworkspace_integration_test.go`, `internal/ideengine/spawn_hub_integration_test.go`, `internal/ideengine/workspacecontent_test.go`, `internal/vscode/config.go`
  - Pattern departures: none

## Integration suite triage

The plan-level verify failed once and passed on its rerun, so these identities are flaky:

- `github.com/Knatte18/loomyard/internal/githubclient.TestAuthRT_HeldCallGetsItsFullDeadlineAfterRelease/cancelled_after_its_own_deadline_passed_during_the_hold_waits_for_the_moved_deadline`
