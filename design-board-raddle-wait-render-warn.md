# Raddle tasks take no depends_on, and a render failure after a save warns

`board-raddle-wait-render-warn` · Task · bug, enhancement, board, stencil · running · Code-Burler-Review

## A raddle task never waits on another task

The raddle task tmux-verbs-outside-tent stood waiting on another task, first area-network-policy and then tent-creel-dobby (2026-12-11).
Raddle only splits a decision record into tasks and reads the board as it stands, so it never needs to wait on anything (operator, 2026-12-11).
The orch set the wait because lym tells it to:
the `ly:board` skill says to give a Sketch dependencies in its promotion,
and `contracts/stencils/autonomy/autonomy-kind-notice.md` says to promote a landed Sketch with `depends_on` on the tasks that change its packages.

Fix: a Sketch promotes with no `depends_on`, and the board refuses one on a `raddle` task.
The waits go on the parts raddle files, as its proposal already sets them.
Drop the two texts that ask for it.

## A render failure after the save is reported as saved with a warning

`boardCriticalSectionRollingBack` checks the render and its file names before `store.Save`, but `RenderToDisk`'s file writes still run after the save.
A disk failure there, such as a full disk, returns an error for a write whose board.json and decision records already changed,
and a retry then meets "already exists" or "not found".

Fix: return the saved write's result with a render warning instead of an error when `RenderToDisk` fails after the save.
