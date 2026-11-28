# Plan: board viewer, its server and the VS Code keys

## Batches

- `01-board-view-projection`: done after 1 attempt(s)
  - Files changed outside its targets: `.gitattributes`, `cmd/lym/testonlycode_linux_test.go`, `internal/boardengine/expect.go`, `internal/boardengine/expect_test.go`, `internal/boardengine/render.go`, `internal/boardengine/view.go`, `internal/boardengine/view_test.go`, `internal/boardserve/server.go`, `internal/boardserve/write.go`
  - Pattern departures: 1: board-view-projection: PATTERN-test-only-code — BoardRevision and Board.View stay in production files with temporary allowlist entries, since their first main caller is not yet written; 2: entry-revision-check: PATTERN-test-only-code — Board.Expecting stays in a production file with a temporary allowlist entry, since its first main caller is not yet written; 3: viewer-page-asset: PATTERN-test-only-code — ViewerPage stays in a production file with a temporary allowlist entry, since its first main caller is not yet written
- `05-board-server-lifecycle`: done after 1 attempt(s)
  - Files changed outside its targets: `cmd/lym/testonlycode_linux_test.go`, `internal/boardcli/viewer.go`, `internal/boardengine/store.go`, `internal/boardserve/run.go`, `internal/boardserve/state.go`
  - Pattern departures: none
- `07-vscode-tasks-and-keys`: done after 1 attempt(s)
  - Files changed outside its targets: `internal/fabricengine/hubworkspace.go`, `internal/fabricengine/hubworkspace_integration_test.go`, `internal/ideengine/spawn.go`, `internal/ideengine/spawn_hub_integration_test.go`, `internal/vscode/config.go`, `internal/vscode/config_test.go`, `internal/vscode/keybindings.go`, `internal/vscode/workspace.go`
  - Pattern departures: none
