# Board viewer, its server and the VS Code keys

All batches recorded `done`.
The final head is `90d893bd4a64209a68406a13729f1970178d42ba`.
The deviations below are the scope guard's list of files changed outside a batch's own targets; they are informational.

## 01-board-view-projection

Head `49f17ada4a3e264b62e83fe67c246feb01bd9e35`.
Covers the `board-data.js` view projection, the entry revision check on writes, the embedded viewer page and the board server's routes.

The batch first returned `waiting` on the test-only-code guard.
The parent allowed temporary `testOnlyCodeAllowed` entries, with no plan amendment.

Deviations:

- `cmd/lym/testonlycode_linux_test.go`
- `internal/boardengine/expecting_test.go`
- `internal/boardengine/render.go`
- `internal/boardengine/view.go`
- `internal/boardengine/view_test.go`
- `internal/boardserve/server.go`
- `internal/boardserve/write.go`

Departures, all from `PATTERN-test-only-code`, each a temporary `testOnlyCodeAllowed` entry for a function whose `main` caller arrives with `lym board serve`:

- Card 1 (fix): `boardengine.BoardRevision` and `boardengine.Board.View`.
- Card 2: `boardengine.Board.Expecting`.
- Card 3: `boardengine.ViewerPage`.

## 05-board-server-lifecycle

Head `015ab5a6bbc22a99224f5f3b9007e22e4407f98c`.
Covers the board server's lifecycle and the `lym board serve` and `lym board open` verbs.

Deviations:

- `cmd/lym/testonlycode_linux_test.go`
- `internal/boardcli/open.go`
- `internal/boardserve/lifecycle.go`
- `internal/boardserve/run.go`

Departures: none.

## 07-vscode-tasks-and-keys

Head `90d893bd4a64209a68406a13729f1970178d42ba`.
Covers the `board open` worktree task and its keys, fabric's workspace-content seam and the `beam start` workspace task.

Deviations:

- `internal/fabricengine/hubworkspace.go`
- `internal/fabricengine/hubworkspace_integration_test.go`
- `internal/ideengine/spawn_hub_integration_test.go`
- `internal/vscode/config.go`
- `internal/vscode/config_test.go`
- `internal/vscode/workspace.go`

Departures:

- Card 8, `PATTERN-test-only-code`: a temporary `testOnlyCodeAllowed` entry for `fabricengine.InstallWorkspaceContent`, whose caller card 9 adds, removing the entry.
