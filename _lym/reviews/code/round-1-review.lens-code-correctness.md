```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I traced each function and branch the diff adds or changes through concrete inputs.

**Per function or branch: the case I ran, and the result**

- `Board.Prune`, apply with three done entries (`plan`, `plan-a`, `plan-b`) and a store that names them all: `store.Prune` removes all three, `offBoard` returns `["plan"]`, the save runs, then afterSave removes `raddle/plan/`, then the render and `spawnSync` run. **Correct.**
- `Board.Prune`, dry run: `noWrite{}` returns before the save and before afterSave, and `result.RaddleStores` is still filled. **Correct.**
- `Board.Prune` when `ReadRaddleStore` fails: the error is logged, the zero `RaddleStore` goes to `offBoard`, which returns `[]string{}`. A dry run and an apply report the same thing and nothing is removed. **Correct.**
- `Board.Prune` when a later check refuses (for example `checkRunLocks`): it errors before the save and afterSave, so nothing is removed. **Correct.**
- `Board.Prune`, apply that removes only stores and no entry: `boardWriteDraft` returns `changed == false`, so no event is recorded. `spawnSync` still runs and the pusher's stage-all commit carries the deletion. The new `nil` result in place of `[]string` is harmless, because `boardWriteDraft` reads `result` only for `mergeResult` and `ImportResult` (`internal/boardengine/events.go:194-258`). **Correct.**
- `Board.Prune` when afterSave's `os.RemoveAll` fails on the second of two stores: `board.json` is already saved with the entries pruned and there is no rollback. The first store is gone. `followDecisionRecords`, the render and the sync are skipped. The caller gets `PruneResult{}` plus an error. **Incorrect.** See finding 2.
- `RaddleStore.offBoard` with an empty store: returns `[]string{}`. A Sketch on the board keeps its store. A Sketch off the board with one filed slug still on it keeps its store. A Sketch off the board with an empty `Filed` list is removed. **Correct.**
- `listStoredSketches`, path `raddle/x/store.json` deleted in a first-parent commit: the sketch is `x`, the path matches `RaddleStoreRecordRel`, the read at `commit.SHA` is not found, and the store is read at `Parents[0]`. **Correct.**
- `listStoredSketches`, path `raddle/x/sub/store.json`: the computed sketch is `sub`, the path does not match `RaddleStoreRecordRel`, so it is skipped. **Correct.**
- `listStoredSketches`, path `raddle/x/store.json` modified rather than deleted: the file is found at `commit.SHA`, so it is skipped. **Correct.**
- `listStoredSketches`, root commit: skipped because it has no parents. A root commit cannot delete anything, so nothing is lost. **Correct.**
- `listStoredSketches`, a merge commit on the first-parent line that brings in a deletion from its second parent: `logEntry` diffs against the first parent, so the deletion shows up. **Correct.**
- `listStoredSketches`, ordering: the tip store is appended first, then removed stores in newest-first `Log` order, and the stable sort by Sketch keeps that order. **Correct.**
- `raddleRow` on a removed store whose slug or filed part slugs a later store reuses: `tagsBySlug[part]` holds every archive tag of that slug, whichever store filed it. **Incorrect.** See finding 1.
- `raddleFileAt` when the path is absent: returns `found == false`. Any other error is wrapped and names the revision. **Correct.**
- `boardcli` prune output when `Removed` is nil: it becomes `[]`, and `RaddleStores` is never nil on success. **Correct.**
- `cleanupcli` board segment: reads `pruned.Removed` correctly. Whether it should also surface `raddle_stores` is for the affected-set lens. **Correct.**
- `battencli` land: only logs the result. **Correct.**

**Findings**

1. **MEDIUM, design.** Location: `internal/reportengine/raddle.go:183-213` (`raddleRow`), reached through `listStoredSketches`.
   - Summary: a reused Sketch slug or filed part slug double-counts actual cost across stores.
   - Detail: the diff lets the slug guard leave with the store, so a later raddle run can reuse a pruned Sketch's slug or its filed part slugs. The new doc at `raddle.go:62-63` says such a Sketch "shows once per store". But `raddleRow` adds the cost of every archive tag for a filed slug, with no bound by store. Each store's row therefore sums the runs of both stores' parts, and a part the newer store has not landed shows as landed in the older row.
   - Evidence: `internal/reportengine/raddle.go:187` (`tags := tagsBySlug[part]`, all tags of that slug) and `raddle.go:62-63` (the doc's claim).
   - Fix: limit each store's tags to its own lifetime. For example, take tags committed after the store's recorded `Created` stamp and, for a removed store, before its deletion commit.

2. **LOW, design.** Location: `internal/boardengine/board.go` `Board.Prune`, afterSave closure, together with `boardCriticalSectionRollingBack:249-252`.
   - Summary: when afterSave fails partway through removing stores, the prune is left half-applied, misreported and with orphaned files.
   - Detail: `board.json` is already saved with the entries pruned and no rollback is passed. Stores removed before the failure stay removed. `followDecisionRecords` is skipped, and a retry cannot redo it because the entries are already gone from `loaded`, so the pruned entries' `decision-&lt;slug&gt;.md` files are orphaned. The render and the sync are skipped. The caller gets `PruneResult{}` with an error, although entries were removed.
   - Evidence: `internal/boardengine/board.go:249-255` (afterSave runs before `followDecisionRecords`, with no rollback) and the diff's new `Prune` afterSave that returns on the first `RemoveAll` error.
   - Fix: remove the stores after the decision-record step and render, best effort with each failure logged, or remove them all and join the errors so the entry prune still completes its follow-up steps.

**Tool calls**

- `sed` of `internal/boardengine/events.go` lines 180–260: the manifest lacked `boardWriteDraft`'s body, and I needed to know whether it read Prune's old `[]string` result.
- Read of `internal/reportengine/raddle.go` lines 143–222: the diff showed only some hunks of `raddleRow`, and I needed its tag-summing loop to trace reused slugs.

I created no throwaway repositories.
