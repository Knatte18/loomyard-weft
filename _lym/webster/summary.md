# Board viewer, its server and the VS Code keys

All three batches recorded `done`.
No batch reported departures or renames, and no recovery ran.
The scope guard's deviations are files changed outside a batch's own targets, and are informational.

## 01-board-view-projection

Intent: the `board-data.js` view projection, the stale entry-revision refusal, the embedded `board.html` and `boardserve`'s HTTP handler.
Head `d9aa7300bc6da43d5231c8872e75f97126455b89`.

Deviations:

- `cmd/lym/testonlycode_linux_test.go`
- `internal/boardengine/expect.go`
- `internal/boardengine/expect_test.go`
- `internal/boardengine/view_test.go`
- `internal/boardserve/server.go`
- `internal/boardserve/write.go`

## 05-board-server-lifecycle

Intent: the server's single-instance lock, state, launcher and watch loop, and `lym board serve` and `lym board open`.
Head `2f522c5c00d2c9b8deb44be3f6a074fddf879996`.

Deviations:

- `cmd/lym/testonlycode_linux_test.go`
- `internal/boardserve/run.go`
- `internal/boardserve/state.go`

## 07-vscode-tasks-and-keys

Intent: the `board open` worktree task and its keys, fabric's workspace-content hook and the `beam start` workspace task.
Head `95a14be9eaf2534fb893f4e7d50c6efdada25a36`.

Deviations:

- `internal/fabricengine/hubworkspace.go`
- `internal/vscode/config_test.go`
