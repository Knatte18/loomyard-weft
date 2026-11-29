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
