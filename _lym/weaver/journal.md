## Batch 01-board-view-projection, attempt 1

Card 1 (board-view-projection) is committed as 8a0a0dcc4, with its fix in ea3bd94a9.
renderFiles(stored, rendered, ...) builds the board's files and board-data.js; Render keeps its signature.
view.go holds BoardView, EntryRevision (returns an error), BoardRevision, Board.View and buildView(stored, board).
FabricReplay.Claims claims board-data.js, so a commit touching it replays through the by-entry merge.
BoardRevision and Board.View have no production caller until the board server lands, so testOnlyCodeAllowed
in cmd/lym/testonlycode_linux_test.go lists them; the guard flags each entry as stale once a later change wires it in,
and that change removes the entry.
Sections: Ready is always listed; Running only when a task runs. A done project's tasks show no README row,
since a done project never renders its own tables, so the projection lists them under their layer section.

## Batch 02-entry-revision-check, attempt 1

Card 2 added Board.Expecting, the StaleEntryError type and the checkExpected check in boardCriticalSection.
Board.Expecting has no production caller yet, so it was not reachable from a main package and the test-only-code guard flagged it;
I added it to testOnlyCodeAllowed in cmd/lym/testonlycode_linux_test.go, naming the later board server as its caller.
The board server's change must remove that entry when it wires Expecting into production code.
The card gate's lint-comments step rejected two over-long comment sentences, fixed by a cold fixer in comment-only edits before the commit.

## Batch 03-viewer-page-asset, attempt 1

Card 3 (viewer-page-asset) is committed as a331ed4b1, with its batch-gate fix in 1136410ac.
internal/boardengine/board.html is the embedded viewer page; viewer.go declares viewerPage, ViewerPage and BoardPageFile.
renderFiles writes board.html beside board-data.js; FabricReplay.Claims claims both names.
ViewerPage has no production caller until the board server lands, so cmd/lym/testonlycode_linux_test.go lists it;
the server change must remove that entry when it wires ViewerPage in.
The page reads the token from the URL fragment as t=<token> (fragment #t=<token>) and keeps it in sessionStorage;
the launcher written by open must use that fragment form.
The projection carries waits_on handles only, not the full depends_on slugs, so the edit form cannot prefill depends_on:
a blank field omits depends_on, so a page edit cannot clear dependencies.
The server's write route must accept an omitted depends_on as keep.
The page builds its markdown body as DOM nodes with textContent, not through an escape function; no JavaScript runtime runs here,
so the in-browser behaviour is untested.

## Batch 04-board-server-routes, attempt 1

Card 4 (board-server-routes) committed as db48c3ce6, with its fix in 33a4724dd.
internal/boardserve holds the handler: Server, NewServer, ServeHTTP, BoardChanged and beginDrain, with the page writes in write.go.
Nothing imports boardserve yet, so the test-only-code guard does not visit it and it needs no allowlist entry.
The four internal/boardengine entries in testOnlyCodeAllowed (BoardRevision, Board.View, Board.Expecting, ViewerPage) stay until card 6 imports boardserve into main; then remove them, or the guard reports them stale.
The write body decodes through json.Unmarshal, because PATTERN-tolerant-records bars DisallowUnknownFields: the card's refusal of an unknown top-level key is dropped (Pattern-Departure trailer in 33a4724dd).
An unknown field inside fields is still refused by the operation's field list.
Server.BoardChanged reads board.json's revision and wakes the long polls; applyWrite calls it after each successful write, so card 5's watch loop must call it on each board.json change.
The server takes a built *boardengine.Board and does not build one; card 5 or 6 builds it, with the strand name empty for the operator's writes.
A task created with no status is created in draft, so a test that needs an empty status releases it first.
Card gate: tier0 42 of 42. Batch gate: tier0 42 of 42, guard tier0 240 of 240, guard tier1 4 of 4; tier2 and tier3 did not run.

## Batch 05-board-server-lifecycle, attempt 1

Card 5 (board-server-lifecycle) is committed as 7374a05fd. The card gate is green (tier0: 509 passed, 0 failed); the batch gate is green (tier0: 30319 passed, 0 failed; tier1: 36 passed, 0 failed). Tier2 and tier3 did not run.
Run takes Options.PollBound as ServerConfig.LongPollBound. withDefaults fills nil Now, After, Replaced and Watch; in production set Replaced to selfexec.New().Replaced and leave Watch nil for fswatch.Watch.
The state file's reads and writes lock state.json.lock, beside it through lock.TrackedFileLockPath. server.lock is held only by a serving server, so a reader that took it would block until exit.
Options.Log nil makes server.log the sink. The pid line goes to the sink, so a caller that passes Log gets no pid line in the file.
Tests use LockWait of one second, the floor, rather than a sub-second value.
The Windows files (owneronly_windows.go and its test) compile only for windows and were not built or run here.
Card 6: boardserve is still not imported by any main package, so the four boardengine entries in testOnlyCodeAllowed stay until card 6 imports it.
The card gate's lint-comments step rejected eleven comment findings in run.go, run_test.go, state.go and dirs.go; a cold fixer rewrapped them before the tier0 pass.

## Batch 06-board-serve-open-verbs, attempt 1

Card 6 added lym board open and lym board serve (one commit, edc8d6d5). Card gate tier0 green; batch gate tier0 and tier1 green; tier2 and tier3 did not run.
The four boardengine entries in testOnlyCodeAllowed are gone: main reaches them through boardcli and boardserve.
startOpener lives in open.go, not the per-platform files: the spawn-observability guard needs internal/logger in any file calling exec.Command. The platform files keep openerName and openerArgs; recorded as a Pattern-Departure trailer.
The integration test uses hubforge.TemplatePairSlug; hubforge refuses any other pair name.
The Windows opener and owner-only paths were compiled by the test build for linux only; the windows files are unbuilt here.

## Batch 07-vscode-tasks-and-keys, attempt 1

Card 7 is committed as e5b2dd111 ("7: ide: board open task and the board and beam keys").
The card gate and the batch gate both exited 0; tier0 and tier1 passed, and tier2 and tier3 did not run.
writeAttachTask became writeWorktreeTasks, which writes reed attach and board open; beamStartTaskLabel is declared in internal/vscode and used only by the keybindings table so far.
Card 9 must not put beam start into a worktree tasks.json: the card's tests assert exactly two tasks there.
Two tests the card did not list asserted a single task and were updated: TestWriteConfigFallsBackToBareName and TestWriteConfigLeavesUndecodableSettingsAlone.
The card gate's summary line printed "118 failed" with exit 0 and no FAIL line in the output; judge a gate by its exit code and the FAIL lines in its stdout.

## Batch 08-workspace-content-seam, attempt 1

Card 8 added fabricengine.WorkspaceContent and InstallWorkspaceContent; vscode.BuildWorkspace takes a members map and splices it after settings.
InstallWorkspaceContent has no production caller until card 9 installs the ide hook from cmd/lym, so cmd/lym/testonlycode_linux_test.go lists it; card 9 must remove that entry.
regenerateHubWorkspace now builds every file before its first write; a hook refusal writes nothing.
The card gate's summary printed failures with exit 0; judge by the --- FAIL and ^FAIL lines in the stdout file.
The tier1 regeneration tests run only in the batch gate, not the card gate.

## Batch 09-beam-start-workspace-task, attempt 1

Card 9 (beam-start-workspace-task) is committed as 12095b1cb with its batch-gate fix in 9948bec58.
vscode.WorkspaceTasks builds the "tasks" member, one process task labelled beam start; ideengine.WorkspaceContent is the hook,
installed in cmd/lym newRoot beside the pair folder namer; cmd/lym's testOnlyCodeAllowed entry for InstallWorkspaceContent is gone.
The ideengine package's TestMain sets LymBinary to a stand-in path, so the beam start checks expect that seam's value, not bare lym.
The two ide hub checks install the hook with t.Cleanup, which runs when the whole scenario ends, so later steps of that scenario see it.
Card gate: tier0 green. Batch gate: tier0 26102 passed 0 failed; tier1 204 passed 0 failed; guard tier0 4 of 4; tier2 and tier3 did not run.
Commit 12095b1cb carries a stray Pattern-Departure: none trailer that the card does not need; it was left in place, not amended.
