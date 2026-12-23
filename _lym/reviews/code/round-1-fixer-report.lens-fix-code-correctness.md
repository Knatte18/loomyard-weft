```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code the fix changed (lens `fix-code-correctness`).

**MEDIUM. The F1 change left the read retry untested (`readGoGit` in `internal/gitrepo/gogit.go`, step "a read is retried when its object was packed while it ran" in `gogit_test.go`).**
The index is now levelled at the first lookup, not before `read` runs, so the step passes with the retry deleted.
- In the step, the closure commits, repacks and prunes before its first lookup, `handle.CommitObject`.
- That lookup calls `prepareLookup`, then `syncPacks`, which sees the new pack and rebuilds. `reindexCount` becomes 1 and the read succeeds on its first attempt.
- The retry branch (`rebuilt, err := store.syncPacks()` … `return read(repo)`) is never reached. The gate stayed green because both assertions still hold.
- The retry is still needed for a pack written after a read's first lookup, and no step now produces that case.
- The comment on `TestGoGit_StandaloneRepo`, "so only the retry of that read can resolve it", is now false. `PATTERN-gitrepo-client-boundary` also still cites this step as a stale-index regression test.
- A sound step looks up an object inside the closure (such as the old HEAD) before it commits and repacks. It then needs a red-check with the retry removed.

I found nothing else. I traced these by reading, without running them:
- A failed `syncPacks` is returned by every lookup of that read and by `readGoGit`.
- The returned commits in `CommitContains`, `CommitParents` and `CommitTree` are only read for their fields, so no lookup from them runs outside the lock. I did not check the other `readGoGit` callers that return go-git objects.
- The `planSweep` suffix trim, `sleepReleasing` and the two pusher release calls behave as described.

No throwaway repository was created.

Tool calls:
- Read `blobread.go` lines 95-135 and `merge.go` lines 270-390: the context did not show what these callers do with a returned commit outside the store's lock.
