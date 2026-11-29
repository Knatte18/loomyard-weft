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
