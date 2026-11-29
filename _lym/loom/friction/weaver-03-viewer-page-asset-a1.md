Card 3, viewer-page-asset: the card and the batch journal disagreed on the replay claims.

The card has `FabricReplay.Claims` claim both `board-data.js` and `board.html`, but the journal says card 1 already claims `board-data.js`; I claimed `board.html` only. Separately, the page was first embedded into `renderFiles` as the raw variable, so the batch gate's test-only-code guard failed with `ViewerPage` reached by no main package; routing `renderFiles` through `ViewerPage()` fixed it.
