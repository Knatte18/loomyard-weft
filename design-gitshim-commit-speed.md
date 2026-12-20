# Faster forwarded commits and reads through the git shim

`gitshim-commit-speed` · Note · feature, git, shuttle

## Seen

A forwarded commit through the git shim costs about 140–200 ms against 5 ms for the real git.
`internal/gitshim/doc.go` holds the measurements.
Nearly all that is left is the one tenter start the broker makes for the host git of each forwarded write.
A passed read call such as `git rev-parse HEAD` costs 14 ms against 1 ms, since the shim starts the whole lym binary.

## Idea

1. A long-lived confined git worker (recommended): the strand broker keeps one tenter process up per hub or worktree,
   and sends each forwarded write to it, so no write pays a tenter start.
   A commit could come down to about 10–20 ms.
   The worker must restart when the host git policy changes, and be cleaned up with its hub or worktree.
2. One tenter start per forwarded operation: fold every host git step of one operation, such as stage then commit, into one start.
   Part of this landed: the host's three starts per commit became one.
3. A faster tenter start: shorten tenter's own start-up.
   That work is tenter's and is asked of `ten:orch`.

For read calls, the shim script could pass the commonest read forms straight to the real git,
or the shim could be a small binary of its own, so a read call stops paying the start of the whole lym binary.
