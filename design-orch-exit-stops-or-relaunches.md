# Leaving the orch with Ctrl+C twice ends only the orch, and bringing it back is awkward

`orch-exit-stops-or-relaunches` · Note · feature, orch, reed

## Seen (operator, 2026-12-05)

To end a hub the operator typically leaves the orch session with Ctrl+C twice.
That ends the orch alone: the tmux server, dobby and every other strand of the hub keep running, and getting the orch going again is awkward.

## Idea

The orch watcher sees the orch session end and acts on it, one of:

1. Ending the orch ends the whole hub, as `lym area stop` does: tmux server, dobby, runs and every other process.
2. Ending the orch is refused or undone: lym cannot block Claude Code's own Ctrl+C, so the watcher relaunches the orch at once from its last handoff and tells the operator how to stop the hub.

The operator chooses which.