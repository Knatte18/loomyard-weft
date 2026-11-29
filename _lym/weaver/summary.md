# Plan: board viewer, its server and the VS Code keys

## Batches

- `01-board-view-projection`: done after 1 attempt(s)
  - Files changed outside its targets: `cmd/lym/testonlycode_linux_test.go`, `internal/boardengine/render.go`, `internal/boardengine/replay.go`, `internal/boardengine/view.go`, `internal/boardengine/view_test.go`
  - Pattern departures: none
- `02-entry-revision-check`: done after 1 attempt(s)
  - Files changed outside its targets: `cmd/lym/testonlycode_linux_test.go`, `internal/boardengine/board.go`, `internal/boardengine/board_test.go`
  - Pattern departures: none
- `03-viewer-page-asset`: done after 1 attempt(s)
  - Files changed outside its targets: `cmd/lym/testonlycode_linux_test.go`
  - Pattern departures: none
- `04-board-server-routes`: done after 1 attempt(s)
  - Files changed outside its targets: `internal/boardserve/csp.go`, `internal/boardserve/server.go`, `internal/boardserve/write.go`
  - Pattern departures: 4: boardserve: serve the board page, its data and its writes (fix): PATTERN-tolerant-records: the card's refusal of an unknown top-level key in POST /api/write's body is dropped, since the pattern bars refusing an unknown key; an unknown field inside fields is still refused by the operation's field list.
- `05-board-server-lifecycle`: done after 1 attempt(s)
  - Files changed outside its targets: `internal/boardserve/run.go`, `internal/boardserve/state.go`
  - Pattern departures: none
- `06-board-serve-open-verbs`: done after 1 attempt(s)
  - Files changed outside its targets: `cmd/lym/testonlycode_linux_test.go`, `internal/boardcli/open.go`, `internal/boardcli/opener_linux.go`, `internal/boardcli/serve.go`
  - Pattern departures: 6: board: lym board open and lym board serve: PATTERN-child-processes — the spawn-observability guard admits an exec.Command only in a file that imports internal/logger; startOpener moved to open.go, and the platform opener files keep openerName and openerArgs.
- `07-vscode-tasks-and-keys`: done after 1 attempt(s)
  - Files changed outside its targets: `internal/vscode/config_test.go`
  - Pattern departures: none
- `08-workspace-content-seam`: done after 1 attempt(s)
  - Files changed outside its targets: `cmd/lym/testonlycode_linux_test.go`, `internal/fabricengine/hubworkspace.go`, `internal/fabricengine/hubworkspace_integration_test.go`
  - Pattern departures: none
- `09-beam-start-workspace-task`: done after 1 attempt(s)
  - Files changed outside its targets: `cmd/lym/testonlycode_linux_test.go`, `internal/ideengine/spawn_hub_integration_test.go`
  - Pattern departures: 9: ide: beam start task in the hub and beam workspace files: none
