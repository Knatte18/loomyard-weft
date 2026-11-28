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
