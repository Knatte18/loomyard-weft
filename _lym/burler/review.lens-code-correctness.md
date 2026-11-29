```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens over the diff `c42d898..HEAD`, running one concrete case per function, branch and error path.

**List (function or branch: case run, result)**

boardengine
- `New`/`Expecting`: nil `expected`, then a copy carrying one: correct.
- `checkExpected`: nil; absent slug with empty and non-empty revision; matching, stale and project slug; `buildView` failure: correct.
- `StaleEntryError.Error`, its three arms: correct.
- `boardCriticalSection` (`migrateLoaded`, then the check): refusal before any save: correct.
- `EntryRevision`, `BoardRevision` (absent, unreadable), `View`, `buildView` (empty board, done project, dependency with no handle, missing record, layers and notes), `boardDataScript`: correct.
- `renderFiles`, `Render`, `RenderToDisk`, owner-set write: the new files are carried: correct.
- `unmetDependencies`/`afterCell`, `Claims`, `Outputs.Labels`, `IsRunAgentSession`, `ViewerPage`: correct.
- `board.html` checkout with `core.autocrlf`: F7.

boardserve
- `ServeHTTP`/`serveAPI`: wrong host, token and method, unknown path: correct.
- `serveBoard`/`awaitRevision`: no `after`, empty revision, bound, drain, cancel: correct.
- `serveFile`: separator, unlisted name, missing file: correct.
- `serveWrite`, `decodeWrite`: bad type, origin, size, `null` body, unknown key: correct. Record warning: F4.
- `applyWrite`: each op with stale, removed, project, wrong kind and wrong status: correct.
- `contentSecurityPolicy`, `hardenFile`, `Paths`, `ReadState`, `Live`, `PageAddress`, `WriteLauncher`, `Probe`: correct on the single-caller cases.
- `Run`: held lock, each setup failure, serve failure, drain: correct, apart from where its errors end up (F2).
- `watchBoard`: watch failure, closed channel, idle, replaced: correct. Event burst: F1.

boardcli, runproc
- `refuseRunAgent`, `--board-path`: correct.
- `runOpen`: live, spawn, timeout, opener failure, cap: correct. Server that fails or exits: F2, F6.
- `spawnServer`: F2. `startOpener`: correct.
- `serve` wiring: register, `ErrRunning`, emptied strand name: correct.

board.html
- `escapeHTML`, `safeTarget`, `inline`, `markdown` (empty body, `javascript:`, code span inside a link): no injection found.
- `matches`, grouping, `renderEntries`, `renderUnsent`: correct.
- `request`/`write`: F3.
- `editFormFor` submit: correct. `actionsFor`: F5.
- Create form, `start` (`file:`, no token, empty revision poll): correct.

fabric, vscode, ide
- `workspaceMembers`, `regenerateHubWorkspace` (no hook, refused member, unreadable anchor, index alignment), `BuildWorkspace` (nil members, trailing line comment), `WorkspaceTasks`, `WorkspaceContent`, `writeWorktreeTasks`, keybindings: correct.

**Findings**

F1. **BLOCKING, design.** `internal/boardserve/run.go`, `watchBoard`.
- The loop wakes on every `fswatch` event with no one-second floor. Two board writes, or one write's several events, within 100 ms wake it repeatedly. Each wake reads and hashes `board.json` and calls `opts.Replaced()`.
- This breaks `PATTERN-daemon-wakeups`: an unbounded wait "wakes at most once a second". Other event-driven loops in its list wake "never within a second".
- The decision record's carry-over lists this as `watch-loop-no-one-second-floor`, and the code still has no floor.
- Evidence: `run.go` `for { select { case <-events … case <-opts.After(interval) } … }`; `pattern/PATTERN-daemon-wakeups.md` lines 9-11 and 108.

F2. **MEDIUM, design.** `internal/boardcli/open.go` `spawnServer`; `cli.go` `serveCmd`.
- `serve` reports every failure through `outputError(out, …)`, which is stdout. This covers config load or cwd resolution in the pre-run, `Register`, the bind and the state write.
- `spawnServer` leaves `cmd.Stdout` nil and redirects only stderr, so the cause goes to `/dev/null`.
- `open` then waits 15 s and says only "did not answer; its log … opens with its pid". The log does not hold the cause.
- If the child failed before `Run` took the lock, for example on a bad `board.yaml`, the log was never truncated. Its first line is then a previous server's pid, and the way forward tells the operator to end that process.
- Evidence: `open.go` `spawnServer` (`cmd.Stderr = log` only); `cli.go` `serveCmd` (`return outputError(out, err.Error())`); `run.go` truncates only after the lock.

F3. **MEDIUM, design.** `internal/boardengine/board.html`, `request`/`write`.
- `POST /api/write` goes through the same retry loop as reads: a network error, an unparsable reply or any status of 500 or above is resent for up to a minute.
- Case: the write saves, then `Board.View()` fails and `serveWrite` answers 500, or the response is lost. The resend carries the old revision, or a create of a now existing slug. The page then reports "changed since the page read it" or "already exists" for the operator's own saved write, and keeps the form as unsent.
- When every retry fails, the page says "run lym board open" and the server's error message is never shown.
- Evidence: `board.html` lines 372-396 and 413-415; `write.go` `serveWrite` (500 after `applyWrite` succeeded).

F4. **MEDIUM, design.** `internal/boardserve/write.go`, `applyWrite`.
- The `RecordWarning` of `UpsertTaskReporting` and `PromoteTo` is discarded (`_, err :=` in both).
- Case: a page edit of the body of a task with a stored decision record, or a promote of a Sketch whose body changed after its record. The CLI answers with a `warning` that the run reads the record and never the body. The page answers "Saved.", so the operator believes the edit reaches the run.
- Evidence: `write.go` `upsert` and the `opPromote` arm; `siblings.go` `UpsertTaskReporting`; `cli.go` `promoteCmd` (`envelope["warning"]`).

F5. **MEDIUM, design.** `internal/boardengine/board.html`, `actionsFor`.
- An action's answer sets `form.revision = answer.entry.revision` on a dirty edit form, without showing the fresh entry.
- Case: the operator has an unsent title edit made at revision R1. Another writer changes the title (R2), and the poll re-renders while the dirty form is kept. The operator presses `draft`, or presses it on the old row and gets a 409. The form's revision becomes the new one. Save then passes the server's check and overwrites the other writer's title, and no stale refusal or side-by-side view appears.
- This defeats D8 and D10: a stale write is refused and the fresh entry is shown beside the unsent edit.
- Evidence: `board.html` lines 576-580 and 502-504.

F6. **LOW, design.** `internal/boardcli/open.go`, `runOpen`.
- `live` is read once. If it was true and that server then exits before it answers (idle or replaced exit, or a startup failure after taking the lock), the loop keeps seeing a free lock and never spawns.
- It refuses after 15 s and tells the operator to end a process that is already gone. D11 says an `open` during a drain "finds the lock free and starts a fresh server", which holds only if the drain began before the first read.
- Evidence: `open.go` lines 333-369 (`held := live`; no spawn inside the loop).

F7. **MEDIUM, design.** `.gitattributes`, for `internal/boardengine/board.html`.
- The new `go:embed` target is not pinned `text eol=lf`, although the file's own header rule requires it for embedded assets.
- A build from an autocrlf checkout embeds CRLF bytes, so binaries on one hub rewrite `board.html` against each other on each board write.
- The carry-over lists this as `board-html-not-pinned-to-lf`, and it is still unfixed.
- Evidence: `.gitattributes` (no `board.html` line); `viewer.go` `//go:embed board.html`.

**Tool calls**
1. `grep`/`sed` for `statusText`, `renderOwnerWrite` and the beam loop in `hubworkspace.go`: the manifest had only the diff hunks, not the owner-write renderer or the whole loop.
2. `grep` for the bodies of `statusText`, `ownerOf` and `cellText`: the first call did not return `statusText`'s definition.
