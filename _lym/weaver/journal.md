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
