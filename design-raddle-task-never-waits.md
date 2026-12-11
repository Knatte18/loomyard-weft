# A raddle task never waits on another task

`raddle-task-never-waits` · Note · bug, board, stencil

## Seen

The raddle task tmux-verbs-outside-tent stood waiting on another task, first area-network-policy and then tent-creel-dobby (2026-12-11).
Raddle only splits a decision record into tasks and reads the board as it stands, so it never needs to wait on anything (operator, 2026-12-11).
The orch set the wait because lym tells it to:
the `ly:board` skill says to give a Sketch dependencies in its promotion,
and `contracts/stencils/autonomy/autonomy-kind-notice.md` says to promote a landed Sketch with `depends_on` on the tasks that change its packages.

## Idea

A Sketch promotes with no `depends_on`, and the board refuses one on a `raddle` task.
The waits go on the parts raddle files, as its proposal already sets them.
Drop the two texts that ask for it.
