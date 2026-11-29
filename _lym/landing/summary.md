# Start released tasks in a visible, movable release-order queue

Dobby started released tasks in the board's stored order, so the time of a release played no part,
nothing showed which task would start next, and only a front task could get ahead.
Released tasks now form a queue per parent (a beam or the prime), ordered by release time.
Dobby starts the oldest ready one first.

## What changes

- A task's queue holds its parent's released tasks (empty status): an open front task first, then the oldest release first.
- A task held by a dependency, an owner or a hold keeps its place, and starts ahead of later releases once nothing holds it.
- `lym board list` carries each released task's place as `queue`, and `--text` shows it as `q<n>`.
  The generated board files gain a `Queue` column on their ready, dependency-layer and waiting tables,
  and the viewer page shows the place.
- New verb `lym board queue` moves a released task `before` or `after` another of the same queue,
  or `to` `first` or `last`.
  The board skill and the orch role document it.

## Design decisions

- The order is stored as a per-task stamp, `released` in `board.json`, not as a list.
  A write that releases a task from draft, done or no task stamps it.
  A task that returns to an empty status from a run status keeps its stamp, and so its place.
- A released task with no stamp is ordered by its created date, and one with neither runs after every dated task.
- A merge that upserts a removed slug again keeps that entry's stamp.
  A queued entry with no stamp gets its created date as its stamp there.
  One with neither gets no stamp and is ordered by the merged created date, so its place can change.
- A move rewrites stamps alone, so it revises no entry and changes no scope.
  It may also restamp later tasks to keep them in order, and stamp undated tasks ahead of the moved one.
  A move to `last` may stamp a time past now.
- A front task cannot be moved or used as an anchor.
- `lym board queue` is refused for every agent session but the orch's.
  A session with no strand name counts as the operator.
- `released` is output only: an upsert naming it is refused.
- Replay onto origin merges `released` per entry.
  Overlapping moves from two machines can therefore leave an order neither machine made.
- `DobbyTasks` returns views in queue order, and dobby's start loop is unchanged.

## To check by hand

- The release stamp of a new or promoted task, in `stampReleases` (`internal/boardengine/queue.go`).
  `TestReleaseStamp` asserts it for a promoted Sketch,
  but not for a slug that did not exist before the write and is released by it.
- Who `MoveInQueue` admits: check that `isOperatorOrOrchSession` (`internal/boardengine/taskguard.go`)
  lets through only the operator and the orch, and refuses agents such as `ly:board-tidy`.
- Replay of `released`: check that the `TestFabricReplay` rows for a one-sided change and a clash are enough.
- No test covers a merge into the same slug of a queued entry that has no stamp (`Store.MergeTasks`).
- The viewer page's queue place (`internal/boardengine/board.html`) has no test; look at it in a browser.

## Merge danger

**Door:** one-way
**Blast radius:** board

`board.json` gains the `released` key, which a revert does not remove from stored boards.
On a hub where a machine runs an older binary, that binary keeps the key but never stamps it:
a task it releases again keeps its old place,
and a task it releases with no stamp sorts by its created date.
An error in the ordering changes which task dobby starts next.
