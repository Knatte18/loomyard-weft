```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens over the diff's functions, branches and error paths. Findings come from reading the code; nothing was run.

**Cases run**

| Function or branch | Case | Result |
|---|---|---|
| `EntryRevision`, `BoardRevision` | cloned and nil slices; absent `board.json` | correct; the empty revision breaks the page's poll (F4) |
| `View`, `migrateLoaded`, `buildView`, `viewEntry`, `viewSections`, `viewProjects`, `splitLabels`, `waitingOn` | empty board, done project, dependency with no handle, missing record | correct |
| `Expecting`, `checkExpected` | removed, changed, create of a new slug | correct |
| `checkExpected` | create of a slug held by a project | wrong (F5) |
| `renderFiles`, `RenderToDisk`, replay render, `Claims` | missing record, replayed commit | correct |
| `ServeHTTP` checks, `authorized`, `servePage`, `serveFile`, `listsFile` | wrong Host or token, path with a separator | correct |
| `serveBoard` | board changes between `View()` and the revision read | wrong (F1) |
| `waitForChange`, `beginDrain` | drain, bound, cancelled request | correct |
| `serveWrite`, `checkFields` | oversize body, `null` body, extra field | correct |
| `applyWrite` | `BoardChanged` or `View` fails after a saved write | misreported (F11) |
| `create`, `edit`, `promote`, `setTaskStatus`, `statusRule`, `writeFailure` | stale, removed, run status, project slug | correct except F5 and F10 |
| `contentSecurityPolicy` | LF page; CRLF checkout | LF correct; CRLF wrong (F7) |
| `Run` lock, state, bind and drain paths | held lock, failing `Register` or state write | cleanup correct; the error is lost (F2) |
| `watchBoard`, `reviseBoard` | burst of events; closed events channel | floor broken (F6); closed channel correct |
| `Live`, `ReadState`, `WriteLauncher`, `Probe` | missing directory, leftover state | correct |
| `runOpen`, `waitForServer`, `answeringServer`, `awaitOpener`, `startDetached` | free or held lock, dead pid, cap, failed opener | correct |
| `spawnServer` with `serveVerb` | server fails at startup | cause discarded (F2) |
| `refuseRunAgent`, `openVerb`, `productionOpenDeps` | run agent, orch, empty strand, no location | correct |
| Page: `safeTarget`, `inline`, `renderBody`, `takeToken`, filters, grouping | hostile targets, unclosed fence | correct |
| Page: `pollBoard`, `adoptProjection` | absent `board.json`; external change | wrong (F4, F3) |
| Page: `editDefaults`, `requestFields`, `applyWriteAnswer` | existing dependencies, mixed label order, action with an unsent edit | wrong (F8, F9, F12) |
| `BuildWorkspace`, `workspaceMembers`, `regenerateHubWorkspace`, `buildBeamWorkspace`, `WorkspaceTasks`, `WorkspaceContent`, `writeWorktreeTasks`, keybindings | nil members, refused member, unreadable anchor, `LymBinary` error | correct |

**Findings**

**F1. MEDIUM, design.** `internal/boardserve/server.go:223-228`
- `serveBoard` loads `board.View()` first and reads `currentRevision()` afterwards.
- If the watch loop or a write updates the revision between the two, the answer pairs the old projection with the new revision.
- The page then long-polls `after=<new revision>` and does not see that change until another write lands.
- Fix: capture the revision before building the view.

**F2. MEDIUM, design.** `internal/boardcli/open.go:219-222`, `internal/boardcli/serve.go:62-64`
- `spawnServer` wires only `cmd.Stderr` to the server log.
- `serveVerb` reports a `Run` failure (bind, `Register`, state write, lock) through `outputError(out, …)`, which is stdout, so it is discarded. A pre-run config error goes the same way.
- `open` then waits the full 15s and points at a log that holds no cause.
- For a failure before the lock, the log still opens with a previous server's pid, and the refusal tells the operator to end that process.

**F3. MEDIUM, design.** `internal/boardengine/board.html:192-200`, used at `496` and `645`
- `adoptProjection` keeps the first revision seen for each slug, even when no unsent edit exists.
- After another writer changes an entry, the page shows the new content and builds the form from it, but sends the old revision.
- The first Save, Release, Draft, Undraft or Promote is therefore refused as stale although the operator is looking at current data.

**F4. MEDIUM, design.** `internal/boardengine/board.html:228-243`, `internal/boardserve/server.go:219`
- With `board.json` absent, `BoardRevision` returns `""`.
- The page then omits `after`, the server answers at once, and `fetchNext` runs again with no delay, a busy loop that re-renders each time.

**F5. MEDIUM, design.** `internal/boardengine/board.go:134-147` (`checkExpected`), `internal/boardengine/view.go:148`, `internal/boardserve/write.go:146-160`
- `buildView` skips projects, so a create whose slug is a project's passes the view pre-check.
- The write section refuses it with `Fresh` nil, which answers `entry: null`.
- The page reads null as removed (`board.html:286-296`) and shows "Removed entry: <slug> — Another write removed this entry", for an entry that exists and a create that never happened.
- The same happens to a stale edit of an entry whose kind changed to project.

**F6. BLOCKING, design.** `internal/boardserve/run.go:206-227`
- `watchBoard` reads the board on every `board.json` event with no minimum spacing, so a burst of writes wakes it many times within a second.
- `PATTERN-daemon-wakeups` says an unbounded wait wakes at most once a second.

**F7. MEDIUM, design.** `.gitattributes` (no entry for `internal/boardengine/board.html`), `internal/boardserve/csp.go:25`
- A CRLF checkout (autocrlf) embeds CRLF bytes and hashes them.
- The browser normalises line endings to LF before hashing inline script and style, so the policy blocks both and the served page is dead.

**F8. MEDIUM, design.** `internal/boardengine/board.html:628-637` and `606-615`
- The edit form always starts with `depends_on` empty, and the projection carries no `depends_on` list.
- The operator cannot see current dependencies, and typing one replaces the whole list.
- Clearing them is impossible, because an empty field is not sent.
- Dependencies typed on a note create are dropped silently.

**F9. LOW, design.** `internal/boardengine/board.html:628-637`
- Every save resends all fields in altered form: labels reordered types-first (`types.concat(areas)`), and a body's CRLF turned into LF by the textarea.
- The store keeps the sent label order (`ApplyPatch` and `normalizeTask` do not sort), so saving a brief-only edit also rewrites labels.

**F10. LOW, design.** `internal/boardserve/write.go:131` and `173`
- The `RecordWarning` from `UpsertTaskReporting` and `PromoteTo` is discarded.
- A page edit of a discussed entry's body gives no warning that the run reads the stored record, not the body.

**F11. LOW, design.** `internal/boardserve/write.go:115-121`
- If `BoardChanged` or `freshEntry` fails after the write was saved, the answer is a 500 `ok:false`.
- The page reports a refusal and keeps the draft, although the board has changed.

**F12. LOW, design.** `internal/boardengine/board.html:274-276`
- Any successful op on an entry deletes `state.drafts[slug]`.
- Clicking Release, Draft, Undraft or Promote therefore discards an unsent edit typed in that entry's form.

**Tool calls (5)**
1. `cloneTasks` and the label comparison in `runlock.go`: needed to judge revision equality, and neither was in the manifest.
2. `scopeChanged` and `ApplyPatch`: to see how a patch treats label order.
3. The replay render in `replay.go`: the manifest held only its diff and `Claims`.
4. `normalizeTask`: to check whether labels are sorted on write.
5. None further; calls 1–4 are the whole set, so the count is 4, not 5.
