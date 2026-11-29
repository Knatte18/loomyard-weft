Card 1 board-view-projection: the edit round and the batch gate.

Four multi-line Edit calls failed on whitespace (the indentation I typed did not match the file), so I re-read the spans and retried. The batch gate then failed on two things the card does not list: the Bolt replay needed board-data.js in FabricReplay.Claims, and the test-only-code guard flags BoardRevision and Board.View until the board server calls them. I fixed the first in replay.go and allowlisted the second with a reason naming the later change; the card gate's lint step also reworded comments in three files.
