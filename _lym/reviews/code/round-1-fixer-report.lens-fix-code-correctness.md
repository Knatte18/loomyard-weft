```yaml
lens: fix-code-correctness
outcome: reported
```

Task: fix-code-correctness check of the fixer's change set.

**1. BLOCKING: the `readGoGit` F9 branch in `internal/gitrepo/gogit.go` returns wrong successful results over a failed index build.**
Changed text: `_, syncErr := store.syncPacks()` / `result, readErr := read(repo)` / `if readErr != nil && syncErr != nil`, the doc line "so that a missing index never reads as a missing object", and the matching bullets in `pattern/PATTERN-gitrepo-client-boundary.md` and `_lym/landing/summary.md`.

Summary: some closures swallow object-lookup errors and still return nil, so a failed index is not limited to reads that need no object.

Evidence:
- `TagRefs` (`historyreads.go:49-61`) does `commit, err := repo.CommitObject(hash); if err != nil { return nil }`.
- Take a packed repository with one malformed or unreadable `.idx`. `syncPacks` fails and calls `Reindex`. In the read, go-git's `requireIndex` (`object.go:53-70`) returns the load error on the first lookup and leaves a partial non-nil map. Later lookups return not-found.
- Every affected tag is skipped, and `TagRefs` returns an incomplete or empty list with a nil error. `readGoGit` returns it and drops `syncErr`.
- `branchAndTagCommits` (`blobread.go:419`) swallows a `TagObject` error the same way. It keeps the unpeeled tag hash as a tip.
- Before this change, F1 as proposed (return the sync error) would have failed these reads.

One sound change: when `syncErr != nil`, return a successful result only if the read never touched the object store. Alternatively, drop the F9 fallback for index-build failures and keep it only for the pack-directory or ref-only case, making sure object lookups fail loudly there. For example, give the ref-only reads their own path that does not sync.

No other findings:
- `syncPacks` handles a failed build correctly. It leaves `indexed=false`, drops the partial map, and the next call rebuilds from scratch.
- The retry's new `return zero, err` holds for `SHAExists`, `CommitContains` and `PresentTrees`.
- The new mid-read retry step and the tightened absent-sha step were both shown failing with their code broken.

Throwaway repositories created: none.

Tool calls:
- Read `historyreads.go` lines 30-90 and grepped the closures for error handling: only the `readGoGit` call sites were in context, not their bodies.
- Read `blobread.go` lines 405-450 and `refreads.go` lines 72-90: these closure bodies were not in context.
