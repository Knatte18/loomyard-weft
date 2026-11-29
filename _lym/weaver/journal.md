## Batch 01-board-view-projection, attempt 1

Card 1 (board-view-projection) is committed as cab0182bf. Card gate and batch gate pass.
FabricReplay.Claims claims board-data.js here, not in card 3; card 3 adds only board.html.
Board.View, buildView and BoardRevision are allowlisted in testOnlyCodeAllowed (cmd/lym/testonlycode_linux_test.go).
Card 4 calls them from boardserve, so remove those three entries then, or RequireNoStale fails.
The card's test TestRenderBoardData lives in internal/boardengine/view_test.go, a new file.

## Batch 02-entry-revision-check, attempt 1

Card 2 added Board.Expecting, the write section's revision check (expected.go) and StaleEntryError; boardCriticalSection calls it after the load migrations.
Board.Expecting is reached only from tests until card 4's board server calls it: remove its entry from testOnlyCodeAllowed (cmd/lym/testonlycode_linux_test.go) when card 4 lands, or the guard fails.
buildView left that allowlist, since the write section now reaches it; BoardRevision and Board.View stay allowlisted until card 4 too.
The card gate does not run the test-only code guard; the batch gate does, so check a new test-reached function against that allowlist before the batch gate.
