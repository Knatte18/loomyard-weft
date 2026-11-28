## Batch 01-board-view-projection, attempt 1

Card 6 MUST delete the four temporary entries in cmd/lym/testonlycode_linux_test.go once `lym board serve` reaches them:
boardengine.BoardRevision, Board.View, Board.Expecting and ViewerPage (a stale entry fails the guard).
Parent approved them (creel #3424). Until a main imports internal/boardserve, the guard does not look inside it.
boardserve for card 5: NewServer returns (*Server, error); ServerConfig.LongPoll and Now must be set (production LongPoll 50s).
Card 5 drives BoardChanged(revision), beginDrain() and lastAPIRequest(), which reads the making time before any request.
The page reads the token from the whole URL fragment (`#<token>`).
An `after=` that is empty is the revision of an absent board.json and waits; keep the watch loop's revision from BoardRevision.
Encoding/json DisallowUnknownFields is barred by a guard, so decodeWriteRequest checks keys itself.
Outside the cards' targets: board.html is pinned `eol=lf` in .gitattributes (its CSP hashes are over the embedded bytes).
For review of the page: an edit form with unsent text keeps the revision it was filled from across live refreshes,
so another writer's change is refused as stale rather than overwritten.
The projection carries only unmet dependencies, so the edit form sends depends_on only when "replace the list" is ticked.
The page's in-browser behaviour was not run.

## Batch 05-board-server-lifecycle, attempt 1

Cards 5 and 6 are committed; the batch gate passed, and TestBoardServeScenario (tier1) passed on its own run before card 6's commit.
Added outside card 5's targets: boardengine.BoardStoreFile exports the "board.json" name the watch loop filters on.
watchBoard holds a file event back until one second after the previous wake.
The four temporary testonlycode entries are deleted.
The verbs live in internal/boardcli (viewer.go, spawnserver.go, opener_*.go); serve is audience internal, open operator.
Not run: TestHardenFileGrantsOnlyTheOwner and the Windows opener (compile-checked with GOOS=windows go vet only), and a real browser against the launcher.
A very short LockWait in a test can expire before the free lock is tried on a loaded machine.

## Batch 07-vscode-tasks-and-keys, attempt 1

Cards 7 to 9 are committed and the batch gate passed (tier0 and tier1; its tier1 covers the cards' packages, not their dependents).
Card 8 added a temporary testonlycode allowlist entry for fabricengine.InstallWorkspaceContent; card 9 deleted it.
vscode.BuildWorkspace writes each extra member's comma on its own line, since the spliced settings may end in a line comment.
RegenerateHubWorkspace now builds every file before writing; a failed write can still leave the files written before it.
The tasks and key bindings were not tried in a real VS Code window.
