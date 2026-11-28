```yaml
lens: code-scope
outcome: reported
```

Task restated: code-scope lens, tracing each change in `566528b07..HEAD` to a decision and each decision to a change.

**Changes → decision**

| Change | Traces to |
|---|---|
| `view.go` projection, `board-data.js`, `Outputs.Labels`, `migrateLoaded`, `unmetDependencies` and `noteSectionName` refactors | D1 (card 1) |
| `expecting.go`, `StaleEntryError`, check in `boardCriticalSection` | D8 (card 2) |
| `board.html` embed, `viewer.go`, render output | D2, D4, page half of D10 and D11 (card 3) |
| `FabricReplay.Claims` | D3 |
| `boardserve` handler, checks, routes, writes | D9, D10, D13 (card 4) |
| Lock, state, launcher, watch loop, exits, `owneronly_*`, `lymdirs.BoardServeDirName` | D9, D11 (card 5) |
| `readHeaderTimeout`, server `ErrorLog`, probe bypassing proxies, CRLF normalising in the CSP | forced by D9, D11 and D5 |
| `PATTERN-daemon-wakeups`, `daemonwakeups_test.go` | forced by D11 |
| `serve` and `open` verbs, `open.go`, openers | D5, D11, D13 (card 6) |
| `IsRunAgentSession` export, `refuseRunAgent` | D12 |
| `RoleBoardServer`, runproc doc and test | D11, D13 |
| `rerender` Short, CLI file header, package docs, `docs/overview.md` | forced |
| `board open` task, `alt+shift+9` and `alt+shift+0`, `ownTerminalPresentation` | D6 (card 7) |
| Workspace-content seam, member splice, line-comment comma guard, unreadable beam anchor fallback, build-all-then-write | D6 and the 2026-11-17 seam entry (card 8) |
| `WorkspaceTasks`, `ideengine.WorkspaceContent`, root pre-run install, `prerunseams_test.go` | D6 (card 9) |
| Tests | forced by the changes above |
| Temporary `testOnlyCodeAllowed` entries | explained by `Pattern-Departure:` trailers; no `testOnlyCodeAllowed` file is in the net diff |

**Decision → changes**

| Decision | Built by |
|---|---|
| D1 | cards 1 and 4 |
| D2 | card 3, `GET /` |
| D3 | card 3 claims, plus the existing render and sync paths |
| D4 | `board.html` |
| D5 | card 6 |
| D6 | cards 7–9 |
| D8 | card 2 |
| D9 | cards 4 and 5 |
| D10 | card 4 and `board.html`, with the excess below |
| D11 | cards 5 and 6 |
| D12 | card 6 |
| D13 | package layout |
| Added: README folds moot; no `launch.json`; phone goal met; prime open chain and `LY:` title stay out | nothing to build, and the diff builds none |
| Added: workspace seam keeps the schema in `internal/vscode` | card 8 |
| Added: `board.html` and `board-data.js` stay committed (2026-11-19) | cards 1 and 3 |
| Added: `open`'s rerender refusal dropped, line lives in the `file://` page | `open` has no such refusal; `board.html` shows the line |
| Added (parent): both of the above confirmed | same |
| Added: opener waited on through `cmd.Wait` | `opener_linux.go`, `opener_windows.go` |

No decision is left unbuilt. The record edits the arbiter entries ask for (Open risks, support log) sit under `_lym`, which is not review subject.

**Findings**

1. **MEDIUM, class `scope`.** `internal/boardserve/write.go:109-119` (also `:56-60` and `:80-98`)
   - **Summary:** `POST /api/write` with `{"op":"create","fields":{"kind":"project",...}}` creates a project, which the record puts out of scope.
   - **Cause:** `checkRequest` limits field names but never the value of `kind`. `runWrite` passes it straight to `UpsertTaskReporting`.
   - **Why it is excess:** D10 allows "create a task or a note", and Scope Out lists "no ... project create or edit". Card 4's Bound says the page reaches only those six writes.
   - **Evidence:**
     - The upsert accepts `kind` (`internal/boardengine/store.go:526`).
     - A project is made by upsert (the message at `internal/boardengine/project.go:91`).
     - `applyWrite`'s comment already allows a written slug that "is neither a task nor a note" (`write.go:63`).
     - No row in `server_test.go` refuses it.
   - **Reach:** only a hand-built request, since the page's create form offers note and task alone (`board.html:557`).
   - **Same gap on `edit`:** it also accepts a project slug (`write.go:120-122`), given a caller that computes the project's revision itself, because the projection exposes none for projects.
   - **Fix:** refuse a `create` whose `kind` is neither `task` nor `note`, and an `edit` of a project, with a way forward.

**Tool calls** (5 of 6)
1. grep for `KindProject` and `rootProject`: the upsert's kind handling and the root project's fields were not in the manifest.
2. grep for kind-validation spellings: looking for a place that restricts `kind` on upsert.
3. grep for `"kind"` in the store and project files: the upsert's field allowlist was not in context.
4. `sed` of `project.go` and grep of `store.go`: to confirm an upsert may create a project.

That is 4 calls, not 5.
