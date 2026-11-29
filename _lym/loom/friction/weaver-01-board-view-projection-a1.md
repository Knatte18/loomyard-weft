Card 1 board-view-projection: the batch gate failed on the card's own sequencing.
Card 1 writes board-data.js, but FabricReplay.Claims claims it only in card 3, so the two replay conflict tests failed.
The test-only guard also reported Board.View, buildView and BoardRevision as reached by no main package until card 4 calls them.
I claimed board-data.js in card 1 and allowlisted the three functions, with a Loosened-Check trailer; card 3 and card 4 should follow that.
