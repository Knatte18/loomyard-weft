# Tear down a halted review's pair once its branch and PR are gone

A review task's run that halts at a row kept its pair after origin's reviewed branch and its pull request were gone, until the operator resumed or cancelled the run.
A landed review's pair already went once neither stood; a halted one never did.
This change gives the dobby's leftover teardown a kind for a halted review, so its pair goes the same way.

## What changes

- `dobbyengine.RunView` gains `Review`, set by `battencli` from the board entry's `origin_branch`.
- `leftoverKind` returns the new `LeftoverHaltedReview` for a run in the FSM state `halted` that reviews a branch.
  The usual exclusions hold: no pair on disk, a pass in flight, a held driver lock, a cancel under way, a pause, a Bolt hold or another owner machine.
  A halted run whose entry ended and whose batten state is not running still takes the `ended` kind, as before.
- `beamcli`'s `tearDownLeftover` asks `reviewtask.TaskStands` for that kind.
  While origin holds the reviewed branch or its pull request is open, it keeps the pair with a `PairKeptError` naming why.
  Otherwise it removes the pair through the pair teardown with `Landed` set, as for a landed run.
  For a review pair the teardown removes it locally, with a snapshot tag over its uncommitted paths, and marks the board entry done.
- The kept-pair choice moved into `landedpair.go` (`leftoverPairStays`), which keeps `dobbydeps.go` under its file-length limit.

## Design decisions

- The subject check runs in the teardown, not when the run view is built.
  The run view is built every tick, and `TaskStands` reads origin and possibly GitHub.
  Inside the teardown, the check runs only when a leftover pair's wait runs out, so a halted review whose subject stands is checked at the leftover backoff: one probe interval first, then doubling up to an hour.
  The run view therefore carries that the run is a review, not that its subject is gone.
  The kind is cheap to judge on every tick, and the backoff paces the origin read.
- A halted review whose subject stands logs one `teardown <slug> kept: ...` line per episode, as a landed pair kept for an owed landing does.
- Only the FSM state `halted` counts: a blocked or failed inner run, or one awaiting its parent.
  A paused run is the operator's hold and stays out.

## Tests

- `TestLeftoverKind` gains rows for a halted review, for one whose entry ended while batten still reads running, and for one under a pause or with a pass in flight.
  It also covers a running review and a halted run that reviews nothing.
- `TestTearDownLeftovers_RemovesALandedACancelledAndAHaltedReviewPairAndTheirWorkspaceFolders` adds a review pair over a branch on the code origin.
  The teardown keeps it with the halted-review reason while origin holds the branch.
  Once the branch is deleted, the teardown removes the pair and its workspace folder and marks its board entry done.

## Merge danger

**Door:** one-way
**Blast radius:** dobby
