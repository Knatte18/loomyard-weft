```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code this fix round changed (the fix-code-correctness lens).

**[MEDIUM] F1's upper bound can drop the last part's own run.** Concerns `internal/reportengine/raddle.go`: `runsWhileLive(tagsBySlug[part], entry.Created, store.removedAt)` and `storedSketch{..., removedAt: commit.Committed}`.
- A removed store drops every tag committed after the board commit that deleted its `store.json`. That only holds if a part's archive-tag commit is always committed before the prune that removes the store.
- Nothing I read establishes that. The landing calls `board.Prune(true)` itself, in `PruneBoard` at `internal/battencli/land.go:172-179`. So the store can be removed by the landing of its last part, while that run is still landing.
- `TagRef.Committed` is the tagged records commit's committer time (`internal/gitrepo/historyreads.go:29`). If the run's records tip gets a commit after the landing's board prune, that tag falls outside the bound. The row then lists the part as Unlanded and its cost goes missing.
- The comparison also crosses two repositories' commit clocks: the board commit time against the records commit time.
- A bound with no such ordering assumption: give a tag to a store only if no later store of the same part slug has a `Created` at or before the tag's time. In other words, the upper bound is the next reusing store's `Created`, not the removal time.
- This is unverified: I could not find, within the call budget, the code that writes the archive tag, or when the run's last records commit happens relative to `PruneBoard`.

**Checked and holding:**
- **`runsWhileLive`:** tags at 40 and 80, `created` at 10, `removedAt` at 60 gives [40]. `created` at 70 with a zero `removedAt` gives [80]. Zero bounds pass every tag.
- **Existing rows:** they all have zero `Created`, and the one removed store has tag 40 against a removal at 60, so they are unchanged.
- **New test row:** it fails with the filter removed (got 7 and 7, want 1 and 6), as the fixer's red-check showed.
- **`Created` decoding:** `ParseRaddleStoreEntry` is a plain `json.Unmarshal` into a struct with a `created` field, so `Created` is decoded.
- **F3 dry run:** `Prune` returns `noWrite` and every step after the mutation is skipped (`internal/boardengine/board.go:117`, `:161`). The changed afterSave never runs on a dry run.
- **F3 apply:** afterSave now always returns nil, and `result.RaddleStores` holds only the removed Sketches and is never nil. Neither caller, `lym board prune` nor the landing's `PruneBoard`, depended on the removal error.
- **F2:** `pruned.RaddleStores` is never nil on any path that returns. `offBoard` returns `[]string{}`, and so does a read failure, and afterSave uses `make(..., 0)`. No cleanupcli test compares the board segment's map exactly.
- **F5:** doc only.

No throwaway repository created.

Tool calls:
1. `ParseRaddleStoreEntry` and the start of `boardCriticalSectionRollingBack`: to confirm `Created` decodes and to find the dry-run path. My context lacked the parse body.
2. Grep of `internal/battencli/land.go`: to find where the landing prunes. Not in context.
3. `land.go:120-200` and the list of archive-tag writers: to see the prune's place in the landing. Not in context.
4. Grep of `internal/fabriccore/ownerarchive.go`: to find what an archive tag names. Not in context.
5. Grep of `internal/fabricengine/housekeeping.go`: same purpose, inconclusive. Not in context.
