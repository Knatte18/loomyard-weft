## Batch 01-board-view-projection, attempt 1

The batch gate passes. Commit fe78b8d44 adds two TEMPORARY testOnlyCodeAllowed entries in
cmd/lym/testonlycode_linux_test.go (internal/boardengine.Board.View and internal/boardengine.BoardRevision),
on the parent's decision (creel #3675). The batch that wires the board server into lym MUST remove both entries and
their comment line: the guard fails on a stale entry. No card lists that edit.
Later cards that add API ahead of the wiring may trip the same guard.
Beyond card 1: commit 833c3ae5f makes FabricReplay.Claims claim board-data.js (with its test row and doc.go line),
because two replay integration tests conflicted without it. Card 3 only has board.html left to claim.
For later cards: EntryRevision returns (string, error); buildView returns (BoardView, error);
BoardView.Sections holds only sections that hold an entry; ViewEntry omits zero created and revised.

## Batch 02-entry-revision-check, attempt 1

Card and batch gates pass. Commit 33c2befea adds a TEMPORARY testOnlyCodeAllowed entry for
internal/boardengine.Board.Expecting, on the parent's decision (creel #3686).
Temporary entries now in cmd/lym/testonlycode_linux_test.go, all under one comment:
internal/boardengine.Board.View, internal/boardengine.BoardRevision, internal/boardengine.Board.Expecting.
The batch that wires the board server into lym MUST remove them and the comment (a stale entry fails the guard).
The same decision lets later batches add such an entry for API ahead of the wiring; list each in the report.
For later cards: StaleEntryError is returned as a pointer (use errors.As), with exported Slug and Fresh *ViewEntry.
Fresh is nil for a removed entry, and also for a create whose slug is a project (BoardView.Entries holds no projects),
so tell the cases apart by the message, not by Fresh alone.
The code is in internal/boardengine/expected.go.

## Batch 03-viewer-page-asset, attempt 1

Card and batch gates pass (commit 7e54e7f4e). The page's browser behaviour has not been run; it is a review check.
Added a TEMPORARY testOnlyCodeAllowed entry for internal/boardengine.ViewerPage, beside View, BoardRevision and
Board.Expecting; the batch that wires the server into lym removes all four and the comment.
Beyond the card: .gitattributes pins internal/boardengine/board.html to eol=lf, so a CRLF checkout cannot change the
embedded bytes (and with them the CSP hashes).
What board.html assumes and cards 4 and 5 must match:
- the launcher's address carries the bare token as the whole fragment (…/#<token>), not key=value;
- write body: slug is top-level, create's kind is inside fields; release, promote, draft and undraft send no fields;
- fields: title, brief, body, project are strings, labels and depends_on are arrays; an edit sends only changed
  fields (possibly {}), and depends_on only when the operator chose to replace the list;
- project is a project slug, and "" means the root (never "root");
- a stale refusal is told apart from other refusals by the "entry" key being present, null included;
- every /api answer, refusals included, must be JSON with a boolean "ok", whatever the HTTP status, or the page retries it;
- an after= value may be empty (no board.json); the page waits 1s between polls that bring nothing new.

## Batch 04-board-server-routes, attempt 1

Card and batch gates pass (commit 7d049d094). internal/boardserve is not imported by any main yet, so the
four temporary testOnlyCodeAllowed entries are still there and no new one was added.
For card 5: NewServer(ServerConfig{Board, BoardPath, Token, Port, LongPollBound, Now}) returns (*Server, error);
Server is the http.Handler; BoardChanged(revision), beginDrain() (safe to call twice) and lastAPIRequest()
(starts at NewServer's Now) drive the lifecycle. Route constants routePage, routeBoard, routeWrite, routeFile
and loopbackHost ("127.0.0.1") are in server.go. The ServerConfig.Board must carry an empty StrandName (D12).
Beyond card 4's text, for review:
- a create of kind project is refused (422), following the record's "create a task or a note" and Scope Out;
- create has no separate view pre-check: Expecting(slug, "") in the write section gives the same stale refusal;
- release/draft/undraft of an entry the view no longer lists go through the write section, which refuses a
  removed entry in its own words without writing; Board.GetTask tells a project apart there.
Unknown request keys are refused by an explicit key list, since DisallowUnknownFields is barred by a guard.

## Batch 05-board-server-lifecycle, attempt 1

Card and batch gates pass (commit d82ec4a52). The Windows files pass a GOOS=windows vet; their test has not run.
The card gate's comment lint failed once and its cold fixer rewrapped comments only.
Beyond card 5's targets: boardengine.BoardFileName (view.go) is new, so the watch names board.json without a second literal.
For card 6:
- Options.Watch has fswatch.Watch's own signature, so pass fswatch.Watch; Now is time.Now and After is time.After;
- LockWait, IdleBound and PollBound have no defaults: the plan gives 5s and 30m, and PollBound must be under a minute
  (no value is set anywhere yet);
- Options.Log must append to Paths.Log (Run truncates that file, then writes the pid line through Log);
- ReadState returns (State, bool, error), Probe(port, token) error has its own 5s timeout,
  WriteLauncher(paths, port, token) returns the launcher path.
The temporary testOnlyCodeAllowed entries are unchanged; boardserve is still imported by no main, and none was added.
docs/overview.md's line for internal/boardserve still describes the HTTP handler alone.

## Batch 06-board-serve-open-verbs, attempt 1

Card and batch gates pass (commit 3f764c9ae); TestBoardServeScenario ran and passed in tier1, and a GOOS=windows vet of
internal/boardcli passes (opener_windows.go has not run). The card gate's comment lint failed once and its cold fixer
rewrapped internal/boardcli/doc.go only.
boardserve is now wired into lym, so the four temporary testOnlyCodeAllowed entries and their comment are removed.
`lym board open` and `lym board serve` exist for the VS Code task of card 7.
Beyond the card: serve also writes a Run error to stderr (the server log of a spawned server), since its JSON envelope
goes to a discarded stdout there.
Still open, in no card's targets: docs/overview.md's line for internal/boardserve describes the HTTP handler alone.

## Batch 07-vscode-tasks-and-keys, attempt 1

Card and batch gates pass (commit 5aefb2571); the TestSpawnScenario steps ran and passed in tier1. tier2 did not run.
The card gate's comment lint failed once and its cold fixer rewrapped comments only.
Beyond the card's targets: TestWriteConfigFallsBackToBareName and TestWriteConfigLeavesUndecodableSettingsAlone asserted
one task, so they now assert both through a new test helper, assertWorktreeTaskShapes (internal/vscode/config_test.go).
keybindings.go gains a runTaskCommand constant.
For card 9: beamStartTaskLabel is in internal/vscode/config.go beside the other labels.
Still open, in no card's targets: docs/overview.md's tree line for internal/boardserve describes the HTTP handler alone.

## Batch 08-workspace-content-seam, attempt 1

Card and batch gates pass (commit 90ae537c1); the new TestRegenerateHubWorkspace rows ran and passed in tier1. tier2 did not run.
The card gate's comment lint failed once and its cold fixer rewrapped the BuildWorkspace doc comment only.
Added a TEMPORARY testOnlyCodeAllowed entry, with its comment line, for internal/fabricengine.InstallWorkspaceContent
(cmd/lym/testonlycode_linux_test.go), under the parent's earlier decision (creel #3686) for API ahead of the wiring.
Card 9 MUST remove both lines when cmd/lym/main.go installs the hook: the guard fails on a stale entry.
For card 9: fabricengine.WorkspaceContent is func(hubPath, beam, anchorPath string) map[string]json.RawMessage, with no
error return; beam is "" for the hub file, whose anchorPath is the prime's. It runs under the hub workspace lock,
so it must take no lock. cmd/lym/prerunseams_test.go lists the installs of the root pre-run.
Still open, in no card's targets: docs/overview.md's tree line for internal/boardserve describes the HTTP handler alone.

## Batch 09-beam-start-workspace-task, attempt 1

Card and batch gates pass (commit a86785019); TestSpawnScenario and TestSpawnAnchoredScenario ran and passed in tier1. tier2 did not run.
The card gate's comment lint failed once and its cold fixer rewrapped the WorkspaceContent doc comment only.
The temporary testOnlyCodeAllowed entry for internal/fabricengine.InstallWorkspaceContent is removed; no temporary entry remains.
The hook is in internal/ideengine/workspacecontent.go; the reed attach and beam start tasks share vscode's focusedTerminalPresentation.
Still open, in no card's targets: docs/overview.md's tree line for internal/boardserve describes the HTTP handler alone.
