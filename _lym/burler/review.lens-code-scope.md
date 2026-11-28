```yaml
lens: code-scope
outcome: reported
```

Lens code-scope: trace each diff change to a decision in the decision record, and each decision to the changes that build it.

**Changes → decisions**

| Change | Card | Traces to |
|---|---|---|
| `view.go`: projection, entry and board revisions, `Board.View`, `migrateLoaded` | 1 | D1, D8 |
| `render.go`: `renderFiles`, `board-data.js`, `unmetDependencies`, `noteSectionName`; `Outputs.Labels` | 1 | D1 |
| `expect.go`, `Board.expected`, `checkExpected` | 2 | D8 |
| `board.html` | 3 | D2, D4, D10 (page), D11 (retry) |
| `viewer.go` in `boardengine`, the render of `board.html` | 3 | D2 |
| `.gitattributes` LF pin for `board.html` | 3 | forced by D2 (bytes verbatim) |
| `FabricReplay.Claims` | 3 | D3 |
| `boardserve/server.go`, `write.go` | 4 | D9, D10, D13 |
| `boardserve/run.go`, `state.go`, `owneronly_*`, `lymdirs.BoardServeDirName` | 5 | D9, D11 |
| `BoardStoreFile` export | 5 | forced by D11 (watch) |
| `daemonwakeups_test.go`, `PATTERN-daemon-wakeups.md`, the one-second event floor | 5 | forced by D11 and the record's constraint |
| `open` and `serve` verbs, `spawnserver.go`, openers | 6 | D5, D11, D12; opener `cmd.Wait` per the added entry of 11-19 |
| `RoleBoardServer`, `runproc` doc and test | 6 | D11, D13 |
| `IsRunAgentSession` export and its callers | 6 | D12 |
| `rerender` `Short` | 6 | forced by D2/D3 |
| `board open` task, two keys | 7 | D6 |
| Workspace-content seam, `BuildWorkspace` members | 8 | D6; added entry on the seam |
| `WorkspaceTasks`, `ideengine.WorkspaceContent`, `main.go` install | 9 | D6 |
| `docs/overview.md`, the `doc.go` files, changed comments, tests | 1–9 | forced by the above |
| New "temporary entry" comment in `testonlycode_linux_test.go` | none | **none** (finding 1) |

**Decisions → changes**

| Decision | Built by |
|---|---|
| D1 | cards 1, 4 |
| D2 | card 3, `GET /` in card 4 |
| D3 | cards 1, 3 |
| D4 | card 3 (in-browser behaviour read in `board.html`, not driven) |
| D5 | card 6 |
| D6 | cards 7, 8, 9 |
| D8 | cards 1, 2, 4 |
| D9 | cards 4, 5 |
| D10 | cards 3, 4 (finding 2: partial on the page) |
| D11 | cards 5, 6, retry in card 3 |
| D12 | card 6 |
| D13 | cards 4, 5, 6 |
| Added: per-body README folds moot | nothing to build; none built |
| Added: no `launch.json`, title premise stale | nothing to build; none built |
| Added: phone goal met by today's README | nothing to build; README unchanged |
| Added: prime open chain and `LY:` title stay out | nothing to build; none built |
| Added: workspace schema stays in `internal/vscode` | card 8 |
| Added: `board.html` and `board-data.js` stay committed | cards 1, 3 |
| Added: `open`'s rerender refusal dropped, line lives in the page | card 6 (no refusal), card 3 (line) |
| Added: parent confirms the two above | same |
| Added: opener waited through `cmd.Wait` | card 6 |

No decision is left wholly unbuilt.

**Findings**

1. **MEDIUM, scope**, `cmd/lym/testonlycode_linux_test.go` (comment above `testOnlyCodeAllowed`)
   - The final diff adds a standing rule that an allowlist entry "may instead be temporary, for a function whose production caller is not written yet".
   - No temporary entry remains: the file's net diff is those two comment lines. The entries that commits 1–3 explained with `Pattern-Departure:` trailers were removed by later cards.
   - No decision or card asks for the rule, and `pattern/PATTERN-test-only-code.md` admits no such category (its "Rule" section allows an entry for a reference shared with other packages' tests, or one reached in a way the analysis cannot see).
   - Fix: delete the two lines.
   - Evidence: diff hunk of `cmd/lym/testonlycode_linux_test.go` at `@@ -44,6 +44,8 @@`; `pattern/PATTERN-test-only-code.md` lines 12–17 and 28–29.

2. **LOW, design**, `internal/boardengine/board.html:301-310` (`freshPanel`)
   - D10 asks that a stale refusal show the fresh entry beside the unsent edit.
   - The panel shows handle, title, slug, status, labels, brief and body. It omits the entry's project and the dependencies it waits on, both of which the edit form can change.
   - If another writer changed either one, the operator cannot see it. `held.revision` is already replaced with the fresh revision (line 462), so a resend of an edited project or dependency list overwrites that change unseen.
   - Evidence: `board.html:301-310` and `459-463`; D10 in `_lym/discussion/decision-record.md`.

Tool calls: none; the inherited context covered the procedure.
