# Report a board write whose post-save render file write fails as saved with a warning

`board-note-slug-followup-c3fbd1` · Note · enhancement, board

boardCriticalSectionRollingBack now checks the render and its file names before store.Save, but RenderToDisk's file writes still run after the save.
A disk failure there, such as a full disk, returns an error for a write whose board.json and decision records already changed, and a retry then meets "already exists" or "not found".
The fix is the second option the original bug named: return the saved write's result with a render warning instead of an error when RenderToDisk fails after the save.

The arbiter of run board-note-slug-path-escape left this work outside the run when it ruled finding F7 of round 1 at Code-Bouncer: Accept the gap: the diff takes the board entry's first fix option, checking the render before the save, so a file write that fails after the save still returns an error.
