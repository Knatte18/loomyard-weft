```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens, tracing the diff's changes to the decisions D1–D13 and the Added entries.

**Per change → decision**

| Change | Traces to |
|---|---|
| View projection (`view.go`, `render.go`, `Board.View`, `migrateLoaded`, `unmetDependencies`, `designFileName`, `Outputs.Labels`) | D1, D8 (card 1) |
| `board-data.js` and `board.html` outputs, replay claims | D2, D3 (card 3) |
| `board.html` viewer page | D2, D4, D10 page, D11 retry (card 3) |
| `expected.go`, `Board.Expecting`, write-section check | D8 (card 2) |
| `boardserve` routes, checks, writes | D9, D10, D13 (card 4) |
| `boardserve` lifecycle, state, launcher, watch loop, `lymdirs` constant, daemon-wakeups list and its test | D11, D9 (card 5) |
| `boardcli` `open`, `serve`, openers, `RoleBoardServer`, `IsRunAgentSession` | D5, D11, D12 (card 6) |
| `rerender` Short rewording, `recordupsert.go` rename | forced by D3 and D12 |
| `board open` task, two keys | D6 (card 7) |
| Workspace-content seam, `BuildWorkspace` members, build-before-write | D6, workspace-seam added entry (card 8) |
| `ideengine.WorkspaceContent`, `vscode.WorkspaceTasks`, `main.go` install | D6 (card 9) |
| Doc updates (`docs/overview.md`, `doc.go` files) and test edits | forced by the changes above |

No hunk is without a decision.

**Per decision → changes**

- D1, D2, D3, D4: built by the projection, outputs, replay claims and page.
- D5: built by `open`.
- D6: built, except the mark refusal on the hub's file (finding 2).
- D8, D9: built.
- D10: built, but wider than it asks (finding 1).
- D11, D12, D13: built.
- Added entries on README folds, `launch.json` and window title, phone goal, and the prime's open chain: nothing to build, and nothing built.
- Workspace-seam entry: built.
- Committed render outputs, dropped `open` refusal, and parent confirmation of both: built.
- `cmd.Wait` opener entry: built.

**Findings**

1. **MEDIUM, class `scope`.** `internal/boardserve/write.go`: `opFields`, `upsert` and `runWrite`.
   - The page's write API creates and edits projects, which is unrequested.
   - D10 licenses "create a task or a note" and "edit a task or a note". Scope Out says "no ... project create or edit".
   - `create` admits a `kind` field and never checks its value. It passes straight to `UpsertTaskReporting`, and `NewTask` (`internal/boardengine/task.go:445`) unmarshals any `kind`, so `{"op":"create","fields":{"kind":"project",...}}` reaches the project path the CLI upsert uses.
   - `edit` never checks the target's kind either, so a project slug with a matching revision is edited.
   - Fix: refuse a `create` whose kind is not task or note, and an `edit` of a project, with a test row for each.

2. **LOW, class `design`.** `internal/fabricengine/hubworkspace.go`: `workspaceMembers`.
   - The mark refusal applies only to a beam's file (`&& beam != ""`). A hook returning `lym.generated` for the hub's file is spliced in and written.
   - D6's acceptance criterion says a regeneration whose hook returns `lym.generated`, `folders` or `settings` "returns an error and writes no workspace file". Card 8 states the refusal without a beam condition.
   - The shipped hook returns only `tasks`, so only a future or faulty hook reaches this.
   - Fix: drop the `beam != ""` condition and add a hub-file row to the regeneration test.

**Outside my lens, noted only:**
- The page sends `entry.revision` as it stands at save time. A live refresh therefore moves an unsent draft onto the newer revision, and the stale refusal never fires.
- `watchBoard` has no one-second floor on file-event wakes.

**Tool calls**
1. A grep of `NewTask`, `KindProject` and `removeStaleBeamWorkspaces`: the manifest lacked `NewTask`, which decides whether `create` accepts a project kind.
