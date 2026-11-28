```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens review of the diff `566528b0..HEAD`.

**Cases run** (function or branch: case, then verdict; "F*n*" names a finding below)

*boardengine*
- `EntryRevision`, `BoardRevision`: unknown keys; absent `board.json`. Correct.
- `buildView`, `viewProjectsUnder`, `viewEntry`: nil board, open project under a done one, missing dependency, no type labels. Correct.
- `viewSection`, `sectionOrder`: done note, draft, layers A to Y, isolated. Correct.
- `boardDataScript`, `Board.View`, `migrateLoaded`: `</script>` body, unmigrated store. Correct.
- `checkExpected`: nil, current, older, removed, create of an existing task or project. Correct.
- `renderFiles`, `RenderToDisk`, `renderOwnerWrite`, `unmetDependencies`, `afterCell`, `noteSectionName`, `Claims`, `Outputs.Labels`: empty and missing-record cases. Correct.

*boardserve*
- `ServeHTTP` checks: wrong Host, missing token, `/api` without slash, `..` in path. Correct.
- `serveBoard`, `awaitRevisionOtherThan`: `after=""`, drain, bound. The server side is correct; for a `View` error see F3.
- `serveFile`: empty name, separator, listed but missing file. Correct.
- `serveWrite`, `decodeWriteRequest`: `null`, array, oversize, unknown key. Correct.
- `applyWrite`, `changeStatus`: unknown op, empty revision, release of a released task, project, removed entry. Correct.
- `create`: non-empty revision (F7). `upsert`, `promote`: record warning (F5).
- `contentSecurityPolicy`, `hardenFile`, `writeState`, `ReadState`, `Live`, `WriteLauncher`, `Probe`: absent directory, leftover state. Correct.
- `Run`: held lock, listen or state failure, exit order, write in flight. Correct.
- `watchBoard`: failed watch, closed events, event within the floor, read error. Correct.

*boardcli*
- `refuseRunAgent`, `checkViewerVerb`, `openBoardPage`, `runOpener`, `startOpener`: orch, empty strand, cap, start failure. Correct.
- `serveBoardPage`, `spawnServer`: server fails before serving (F1).
- `runOpen`, `awaitServer`: free lock, never answers (F1), lock freed during the wait (F6).

*workspace and VS Code*
- `BuildWorkspace`, `WorkspaceTasks`, `workspaceMembers`, `regenerateHubWorkspace`, `WorkspaceContent`, `writeWorktreeTasks`, keybindings: nil members, line-comment settings, unreadable beam anchor, unresolved binary. Correct.

*board.html*
- `linkTarget`, `inlineMarkdown`, `renderMarkdown`, `isRunStatus`: `javascript:`, `//host`, entities, code span in a link. Correct.
- `follow`, `request`: 422 on the board read (F3).
- `makeEditForm`: project dependency (F2). `fillProjects`: selected project removed (F8). `act`: stale refusal with a clean form (F4).
- `makeCreateForm`, `renderGroups`, `renderOrphans`, `render`, offline boot: empty and missing data. Correct.

**Findings**

- **F1. MEDIUM, design.** `internal/boardcli/spawnserver.go:34`
  - The spawned server's failure reasons are lost. Only `Stderr` goes to the log, but `serve` reports every failure as a JSON envelope on stdout, which is nil and so goes to the null device. This covers the `PersistentPreRunE` config or layout errors and `Run`'s register, bind and state errors through `outputError`.
  - A server that fails before taking the lock never truncates the log, so the log still opens with the previous server's pid.
  - `open` then waits 15s and says the log "opens with its pid: way forward: end that process". The log holds no cause and may name a dead or reused pid.
  - Evidence: `spawnserver.go:34`; `internal/boardcli/viewer.go:84` and `:200`; `output.Err(cmd.OutOrStdout(), …)` in `internal/boardcli/cli.go`'s pre-run; the truncate after the lock in `internal/boardserve/run.go`.

- **F2. MEDIUM, design.** `internal/boardengine/board.html:431-433`
  - The edit form prefills "Depends on" by looking each `waits_on` handle up in `board.entries` only. Projects are not entries, so an unmet project dependency stays as its handle, such as `P3`.
  - Ticking "Replace the whole dependency list" and saving sends `depends_on: ["P3"]`, which the board refuses as a dangling dependency, even with the list untouched.
  - Evidence: `board.html:431-433`; `validateWrite`'s slug lookup in `internal/boardengine/store.go`; `viewEntry` putting handles in `waits_on` (`view.go`).

- **F3. MEDIUM, design.** `internal/boardengine/board.html:285-296`
  - `request` returns a 422 body as an answer. When `GET /api/board` gets one (`Board.View` fails, for example on a `board.json` that is briefly unreadable or unparsable), `follow` leaves its loop for good.
  - The page shows the raw error, never retries, never shows the `lym board open` line, and stays frozen after the board recovers. D11 asks for retry with backoff on a failed request.
  - Evidence: `board.html:259` and `:285-296`; `serveBoard`'s `refuse(…422…)` at `internal/boardserve/server.go:181-184`.

- **F4. LOW, design.** `internal/boardengine/board.html:505`
  - On a stale refusal of a one-click action, `act` moves a form's `held.revision` to the fresh revision even when the form is clean. `editForm` then sees equal revisions and does not refill it.
  - The form shows the old title and body under the new revision. Editing that old body and saving passes the revision check and overwrites the other writer's change.
  - Evidence: `board.html:500-506` and `:472-480`.

- **F5. LOW, design.** `internal/boardserve/write.go:133` and `:146`
  - `upsert` and `promote` drop the result's `RecordWarning`. A page edit of a discussed entry's body succeeds without saying that the stored decision record, which the run reads, does not carry the edit. The CLI says so.
  - Evidence: `write.go` (`_, err :=`); `UpsertTaskReporting`'s doc in `internal/boardengine/siblings.go`.

- **F6. LOW, design.** `internal/boardcli/viewer.go:188-204`
  - When `runOpen` first sees the lock held and the holder then goes away (it exits, or fails while starting), `awaitServer` keeps polling a free lock and never spawns.
  - After 15s it tells the operator to end a hung process that no longer exists.
  - Evidence: `viewer.go:160-204`.

- **F7. NIT, design.** `internal/boardserve/write.go:127`
  - `create` passes the request's revision on to `Expecting` instead of `""`, which card 4 states. A create sent with a revision for an absent slug is refused as "removed since the page read it".
  - Evidence: `write.go:118-134`; `checkExpected` in `expect.go`.

- **F8. LOW, design.** `internal/boardengine/board.html:328-337`
  - If the project selected in a dirty edit form leaves the board, `select.value = value` selects nothing and reads back as `""`, which differs from the initial value.
  - Saving then sends `project: ""` and moves the entry under the root without the operator choosing it.
  - Evidence: `board.html:328-337` and `:443-447`.

**Tool calls**
1. `grep` of the layer constants in `internal/boardengine/layer.go`: the manifest lacked the layer names needed to check `sectionOrder`'s range.
