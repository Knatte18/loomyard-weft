# One run's detached HEAD stops the dobby's catch-up for the hub

`dobby-catchup-detached-head` · Task · bug, dobby, fabric · draft

Depends on: [`hub-event-writers`](design-hub-event-writers.md)

## Seen (2026-12-03)

`fabric-redesign-measure` checked out an older commit detached in its own code worktree for a before measurement, as its parent allowed.
The dobby's catch-up from origin then failed on that run's push (`gitrepo: HEAD is detached ... not on a branch`),
and the dobby scheduled nothing for the whole hub until the run checked its branch out again.

## Idea

One run's detached HEAD should not stop the dobby's catch-up for every other run.
The catch-up skips a run whose code worktree is detached, as it would a run with nothing to push,
reports it once, and goes on scheduling; the push of that run waits until its branch is checked out again.
