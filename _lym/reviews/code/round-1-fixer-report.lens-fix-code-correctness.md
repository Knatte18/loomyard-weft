```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the fix change set (commit 860d621d1).

**LOW**: `checkRecurChanges` / `recurGuardedFields` (`internal/boardengine/recur.go`) together with the new `isDone` clause in `recurDue`. A run agent can restart a recurring note the operator stopped by marking it done.
- **Case:** the weekly note `upkeep` is marked done, so it files nothing. A run agent then calls `SetStatus("upkeep", nil)` or upserts `"status": null`.
- **Why it passes:** `status` is not in `recurGuardedFields`, so `checkRecurChanges` accepts the write. `Store.SetStatus` (`store.go:620`) runs only `validateWrite`, and `checkRunLocks` skips an entry with no run status (`runlock.go:179`).
- **Effect:** the next dobby tick files and releases a task with no operator act, which is the hole F1 closes. The park gate already refuses the equivalent act, lifting a park.
- **Fix direction:** refuse a non-operator, non-orch write that takes a recurring note out of done, meaning `isDone(before) && !isDone(task)`. Guarding `status` outright would also refuse marking the note done.

I found no other defect.
- **New and changed code:** `checkRecurChanges`, the Sketch refusal, the rename check, the outsider mark, the `Decide` gate and its wiring behave correctly on the inputs I traced.
- **Tests:** the parent's red check showed the DoneNote row, the rename row, the three run-agent refusal rows and the `file-recurring` table row failing with their code broken.

Tool calls (1):
- Read `checkRunLocks` in `runlock.go` and `Store.SetStatus` in `store.go`, to see whether reopening a done note is restricted anywhere; my context lacked both bodies.

I created no throwaway repository.
