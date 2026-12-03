# Catch-up skips a run whose code worktree is detached

A run whose code worktree had a detached HEAD, checked out by hand for a measurement of an older commit, stopped the dobby for the whole hub.
The catch-up from origin read that run as ahead, since `git rev-list @{u}..HEAD` fails on a detached HEAD and that failure reads as unpushed.
Its push then failed reading the branch, the failure kept the catch-up owed,
and while the catch-up is owed the dobby spawns no pass and starts no task.

## What changes

- `dobbyengine.CatchUpRun` gains `Detached`, and `CatchUpReport` gains `Detached`.
  `CatchUp` gives a run owned here, ahead and detached no push:
  it lists the run as detached and owned here, so its pause intents still apply, and the catch-up succeeds for every other run.
- `battencli`'s `readRunForCatchUp` reads `Detached` through `fabricengine.ReadDetachState`:
  a detached HEAD with no detach marker.
  A detach lym made itself carries the marker, and its push already leaves the code side owed for the pusher, so it is read as before.
- The dobby logs and posts one notice for each run a successful catch-up lists as detached.
  It names the way forward, checking the task branch out again.
  It posts again only after a catch-up has stopped listing the run.
- The orch's role instructions and both darn make-change fragments now say a before measurement uses a separate checkout of the older commit,
  never a detached HEAD in the run's own code worktree.

## Design decisions

- The detached run's whole push waits, its records side included, as the catch-up treats a run with nothing to push.
  Pushing the pair's records alone would need a records-only pair push, which no push path offers today.
  The prime's records still go out with any other run's push.
- The entry offered two remedies for the instructions: a supported way to measure an older commit that keeps the worktree on its branch,
  or instructions that forbid the detach. This change takes the instructions, since the orch already makes such checkouts for a run's agent.

## Tests

- `TestCatchUp` gains a row: a detached run ahead of origin is listed as detached and owned here, gets no push, and the other run is pushed.
- `TestRun_CatchUp` gains a case: the dobby schedules the run's pass after such a catch-up, posts one notice, and posts none on the next catch-up that lists the run.
- `TestHubCatchUp` gains a case over a real hub: with one pair's code worktree detached by hand, the catch-up returns no error,
  pushes the other pair's records and leaves the detached pair's records tip on origin unchanged.
  On the code before this change the catch-up returns the detached-HEAD error.

## Merge danger

**Door:** two-way
**Blast radius:** dobby
