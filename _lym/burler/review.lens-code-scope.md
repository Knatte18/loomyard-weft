```yaml
lens: code-scope
outcome: reported
```

Task: trace every change in the diff to a decision, and every decision to the changes that build it (lens code-scope).

**Per change → decision (card)**

| Change | Traces to |
|---|---|
| `view.go`, `renderFiles` and `board-data.js`, `Outputs.Labels`, `unmetDependencies`, `migrateLoaded` | D1, D3, D8 (card 1) |
| `expect.go`, `checkExpected` in `board.go` | D8 (card 2) |
| `board.html`, `viewer.go` | D2, D4, D10 page, D11 retry (card 3) |
| `replay.go` claims | D3, added "committed render outputs stay" (card 3) |
| `boardserve/server.go`, `write.go` | D9, D10, D13 (card 4) |
| `boardserve/run.go`, `state.go`, `owneronly_*.go`, `lymdirs.BoardServeDirName` | D9, D11 (card 5) |
| daemon-wakeups guard list and `pattern/` line | D11, constraints (card 5) |
| `boardcli` `open` and `serve`, `open.go`, openers | D5, D11, D12; added "waited on through cmd.Wait" (card 6) |
| `runproc.RoleBoardServer`, runproc doc and test | D11, D13 (card 6) |
| `IsRunAgentSession` export and its callers | D12 (card 6) |
| `rerender` `Short` reword | forced by D1/D2 |
| `tasks.json` `board open`, two keys | D6 (card 7) |
| `fabricengine` workspace-content seam, `BuildWorkspace` members | D6, added "workspace schema stays in internal/vscode" (card 8) |
| Newline before the first member after a line comment (`workspace.go`) | forced by the splice |
| `WorkspaceTasks`, `ideengine.WorkspaceContent`, install in `main.go` | D6 (card 9) |
| `docs/overview.md`, package docs, tests | forced by the above |

No change is unrequested. The server's 10s `ReadHeaderTimeout`, `405` method checks and SIGINT/SIGTERM drain are small parts of D9/D11, not separate scope.

**Per decision → changes**

- D1: view projection and `board-data.js`. The root project's brief is empty because the root has none (`render.go:210`).
- D2: embedded `board.html`.
- D3: render manifest, replay claims. The owner-set write gets both names through `Render` (`ownerset.go:331`).
- D4: viewer in `board.html`.
- D5: `open` verb and openers.
- D6: tasks, keys, workspace seam, `beam start`.
- D8: revision and stale refusal.
- D9: server checks, state and launcher.
- D10: routes and page writes.
- D11: lifecycle and `runproc` role.
- D12: run-agent refusal.
- D13: `internal/boardserve` split.
- Added entries on README folds, `launch.json`, the phone view, and the prime open chain and `LY:` title: nothing to build, and the diff builds none of them.
- Added entry on the D6 seam: built as written.
- Added entries on committed outputs and the dropped `open` refusal: built. `open` never reads the Bolt files, and the page keeps the `rerender` line.
- Added entry on `cmd.Wait`: built.

No decision is left unbuilt.

**Findings**

1. **LOW, class `design`**, `internal/boardcli/cli.go` (`serveCmd`, `PollBound: 30 * time.Second`).
   - The server's production long-poll bound is 30s, but card 4 states "the long-poll bound (production: 50 seconds)".
   - No `Pattern-Departure:` trailer or added entry explains the difference. D10's "under a minute" still holds.
   - Evidence: `_lym/plan/04-board-server-routes.md` (`ServerConfig` bullet); the `internal/boardcli/cli.go` diff, `boardserve.Options{... PollBound: 30 * time.Second`.

Outside my lens, noticed in passing: `watchBoard` takes `fswatch` events with no one-second floor (`internal/boardserve/run.go`), and `board.html` has no `eol=lf` pin in `.gitattributes`.

Tool calls:
1. Grep of `rootProject`, `RootProjectBrief` and `renderOwnerWrite`: the manifest lacked the root project's definition (to check D1's root brief) and the owner-set write path (to check D3).
