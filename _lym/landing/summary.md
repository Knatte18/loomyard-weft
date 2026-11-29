# Released tasks start in a queue order the board shows and can reorder

When a run place frees, dobby used to start the first released task nothing holds, in the order the tasks sit in `board.json`.
When a task was released played no part, and nothing showed which task would start next.
The only way to the head of the line was a front task.

This change gives every parent, a beam or the prime, a release queue of its released tasks.
The parent's dobby starts them in that order, the board shows each task's place, and the operator can move a task within the queue.

## What changes

- **Release stamp.** A task entry gains `released`, the time a write last released it, in whole UTC seconds.
  The write critical section (`boardCriticalSectionRollingBack`, through `stampReleases`) sets it on a task the write leaves with an empty status when the task was a draft, done, not a task, or new.
  A task that comes back to an empty status from a run status keeps its stamp and so its place.
  The stamp is output only: an upsert payload naming `released` is refused as an unknown field.
  It is no scope, so neither the run lock nor the revised date reads it.
  The replay merges it as a field.
- **Queue order.** `boardengine.QueueOrder` puts an open front task first, then the oldest release first, and keeps store order for ties.
  An entry released before this change has no stamp, so the queue reads its created date instead.
  `QueuePositions` gives each queued task its 1-based place within its parent's queue.
- **Dobby.** `battencli.DobbyTasks` hands dobby the board in queue order, and `startReady` already starts tasks in the order it receives them.
  A task held by a dependency, an owner or a hold is still queued.
  It keeps its place, and once nothing holds it, it starts ahead of every task released after it.
- **Showing the queue.** `lym board list` carries `queue` on each released task, and `--text` prints it as `q<n>`.
  The board files' Ready and dependency-layer tables gain a Queue column, and the viewer page shows the place among an entry's facts.
- **Moving a task.** `lym board queue {slug|id|handle, before|after|to}` (`Board.MoveInQueue`) moves a released task before or after another task of the same queue, or to `first` or `last`.
  It prints the queue as the move leaves it.
  The move rewrites release stamps only.
  The moved task takes the second halfway between its new neighbours, or one second past the task before it when no whole second is free.
  Each later task that would then tie with or sort ahead of the task before it moves one second later.
  A move that leaves the order as it was writes nothing.

## Design decisions

- A per-entry stamp, rather than a list of slugs kept at the top of `board.json`, keeps the queue inside the existing field-by-field replay and merge.
  A release on one machine and a move on another therefore merge like any other field change.
- The queue is counted per parent, the beam `ParentBeam` resolves or the prime, because each parent's dobby starts only its own tasks.
- A front task stays first and cannot be moved or used as an anchor, since it starts ahead of every other task of its worktree anyway.
- A done task that is reopened counts as a new release and goes to the back.
  A task that returns to an empty status from a run keeps its place.
- `lym board queue` refuses a session of a run's agent through `IsRunAgentSession`, the guard that already stops those sessions from filing tasks.
  Only the operator, or the orch on the operator's word, orders the queue.
- A merge that removes an entry and upserts it again under the same slug drops its stamp.
  The task then sorts by its created date, which a merge sets to the oldest of the joined entries.

## Tests

- `TestReleaseStamp` follows one task through release, edit, run claim, return from a run, draft, re-release, done and reopen.
  It checks the stamp after each step and the refusal of a payload that names `released`.
- `TestQueueOrderAndPositions` pins the order rules (front first, created-date fallback, ties in store order, entries that are not queued last) and the places per parent.
- `TestMoveInQueue` covers each placement: first, last, the middle second of a gap, a shift when no second is free, a move by handle, and a move that changes nothing.
  It also covers each refusal, and checks that a move revises no entry and that `ListTasksBrief` shows the new places.
- `TestDobbyTasks_ComeInReleaseQueueOrder` pins that dobby receives a held task ahead of later releases.
- The CLI's `Queue` step pins the verb's payload, its envelope and `list`'s `queue` places.

## Merge danger

**Door:** one-way
**Blast radius:** board

Once released tasks carry `released` in `board.json`, reverting the change leaves those keys in place.
An older binary keeps them as unknown keys, so they do no harm, but they stay.
If the change is wrong, dobby starts released tasks in the wrong order, or the board shows wrong places.
No entry's scope, status or dependencies change.
