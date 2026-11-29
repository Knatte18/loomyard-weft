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
