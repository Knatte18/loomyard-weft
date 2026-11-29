```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens over the diff's new and changed functions.

**Each function or branch, the case run, and the verdict**

- `Queued`: a task with a nil status, one with `""`, a draft, a note with a nil status. Correct.
- `queueTime`: a stamp set; no stamp but a `Created`; neither set. Wrong in the last case: the zero time sorts the task ahead of every stamped task (finding 3).
- `compareQueued`: front against non-front; two tasks with the same time. Correct, and `SortStableFunc` keeps store order for the tie.
- `QueueOrder`: mixed queued and unqueued tasks, a front task, ties. Correct.
- `QueuePositions`: a beam member, prime tasks, a front task. Correct: places are counted per `ParentBeam`, and the loop breaks at the first unqueued task.
- `stampReleases`, walked over each write path:
  - draft to nil: stamped.
  - done to nil: stamped.
  - note to task on a raddle promote: stamped.
  - run status to nil: keeps its stamp.
  - `""` to nil: keeps its stamp.
  - a renamed slug: `loaded` is renamed first, so it keeps its stamp.
  - an upsert or an upsert-batch patch: keeps its stamp.
  - a merge that removes and re-upserts the same slug: loses its stamp (finding 1).
  - the owner write, `SetStatusPushed` and the replay: none runs a release, and none releases a task, except a replayed commit from an older binary (finding 4).
- `MoveInQueue`:
  - run-session guard: refused before any write.
  - absent selector: refused.
  - same place: `from == at` gives `noWrite`.
  - normal move: only stamps change. Neither `scopeChanged` nor `checkRunLocks` reads `Released`, so no revision and no run-lock refusal.
  - result: `queueSlots` is built from the store and carries the handles already assigned. Correct.
- `checkMovable`:
  - a draft: correct.
  - a front task: correct.
  - a note, or a task with a run status: the way forward is wrong (finding 2).
- `parentQueue`: leaves out front tasks and other parents. Correct.
- `moveTarget`:
  - ends: `first` gives 0, `last` gives `len(rest)`.
  - the moved task as its own anchor: refused.
  - an anchor not in `rest` (a draft, a front task, another parent): refused.
  - an absent anchor: refused.
  - a float64 id: `selects` matches it.
  - Correct.
- `queueStamps`:
  - first: `times[1]-1s`.
  - last: `later(prev+1s, now)`.
  - middle with a gap: the middle second.
  - middle with no gap or a tie: `prev+1s`, then the cascade.
  - a three-way tie with an insert after the first task: gives T+1, T+2, T+3, which is sorted.
  - `len(order)==1`: never reached, since `from == at`.
  - The order comes out as asked. The cascade stops at the first strict gap, so later ties keep store order as before.
  - Wrong case: when `prev+1s` is past now, the stamp lands in the future (finding 5).
- `later`: correct.
- `queueSlots`: the front task first, positions 1-based. Correct.
- `queuePlace` and `anchorSelector`:
  - none, or two, of the place keys: refused.
  - `to` as a number, or as `middle`: refused.
  - `before` as `""` or `null`: refused.
  - `after` as 1.5: refused.
  - `after` as 3: an id.
  - `before` as `T4`: a Handle.
  - a handle-shaped slug such as `t4`: read as a handle, the same as `resolveLookup`'s bare argument.
  - Correct.
- `queueText`, `queueCell`, the Queue column in the board files and `ViewEntry.Queue`: queued and unqueued tasks. Correct.
- The `DobbyTasks` order change: the `startReady` loop, `openFront` (the first match is unchanged) and `holdReadyBeam` notices (only their order changes). Correct.
- The replay `released` field: a move on each of two machines, with the shifted tasks overlapping. Per-entry `lost` keeps origin's stamps for the clashing entries, so the result is sorted but neither machine's order (finding 4).

**Findings**

1. LOW · design · `internal/boardengine/queue.go:143` (`stampReleases`) and `internal/boardengine/store.go:1318-1349` (`MergeTasks`).
   A merge that removes a released task and upserts it again under the same slug rebuilds it through `NewTask`, so `Released` is zero. `stampReleases` does not stamp it, because the loaded entry was a task that was not a draft and not done. It then sorts by the merge's oldest `Created`, which can put it ahead of tasks released before it: the task loses its place.
   Evidence: `store.go:1321` (`NewTask`), `store.go:1329` (`oldestCreated`), and `queue.go:154`, where the `existed`, task and not-draft case does not stamp.
   Fix: carry the removed entry's `Released` the way `store.go:1348` carries `discussed`.
2. LOW · design · `internal/boardengine/queue.go:227-228` (`checkMovable`).
   The refusal for a task that is not queued always names "release a draft task with `lym board set-status …null`" as the way forward. For a note, the step that applies is promote. For a running task (`status "running · …"`), clearing the status is not the step at all.
   Evidence: `queue.go:222-228`.
3. LOW · design · `internal/boardengine/queue.go:90-95` (`queueTime`).
   A queued task with no `released` and no `created` has the zero time, so `QueueOrder` puts it at the head of its parent's queue, ahead of every dated release. Before this change it started in store order.
   Evidence: `dates.go:24`: "An existing entry without a Created keeps none".
4. LOW · design · `internal/boardengine/replay.go:219` and `queue.go:208`.
   - A commit that an older binary replays releases a task without a stamp, and the replay runs no `stampReleases`. That task falls back to `Created`, and an old stamp kept as an unknown key revives its old place.
   - A move rewrites several entries' stamps. When two machines' moves overlap, each entry merges on its own, so the result is sorted but matches neither machine's order.
   Evidence: `replay.go:584-589`, where Apply saves with no stamping, and `queue.go:208-211`.
5. NIT · design · `internal/boardengine/queue.go:293` (`queueStamps`, the `last` case).
   `later(prev+1s, now)` can stamp a time past now when the task before it was stamped in the current second, or was shifted forward by an earlier cascade. A release later in that same second then sorts ahead of the moved task, though it was released after the move.
   Evidence: `queue.go:293` and `queue.go:144`, where a release is stamped `now`.

Tool calls:
1. I read `internal/boardengine/handles.go` (`ParseHandle`) and `internal/boardcli/cli.go` (`resolveLookup`, `isBareSlug`), to judge whether `anchorSelector` reads handles and slugs the same way the main selector does. My context did not hold either definition.
