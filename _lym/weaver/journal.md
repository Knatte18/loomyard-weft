## Batch 01-board-view-projection, attempt 1

Card 1 (board-view-projection) is committed as cab0182bf. Card gate and batch gate pass.
FabricReplay.Claims claims board-data.js here, not in card 3; card 3 adds only board.html.
Board.View, buildView and BoardRevision are allowlisted in testOnlyCodeAllowed (cmd/lym/testonlycode_linux_test.go).
Card 4 calls them from boardserve, so remove those three entries then, or RequireNoStale fails.
The card's test TestRenderBoardData lives in internal/boardengine/view_test.go, a new file.
