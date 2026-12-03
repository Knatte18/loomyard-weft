```yaml
lens: fix-affected-set
outcome: reported
```

No findings.

Task: I re-ran the set searches for F2, F3 and F4. F1's set is the `leakedOutsideAnyTest` callers, which my context already showed.

- **F2:** Both sites that set `repairedEarlier` carry the `rec.Spent == rec.JudgedSpent` condition (`finalize_batch.go:264`, `finalize.go:1390`). The only writers of `Judged` are the rebase at `finalize.go:1451`, which deliberately leaves `JudgedSpent` alone, and `letThrough` at `finalize.go:1534`, which now sets both.
- **F3:** No "since repaired" or "repaired by its change" wording remains in any `.go` or `.md` file outside `_lym`, `.lym` and `.scratch`.
- **F4:** No `TestRerunTargets` reference remains.

Tool calls:
1. A grep over the worktree for the finding-premise sets above (`repairedEarlier` setters, `Judged` writers, the old wording, `TestRerunTargets`), because my context held no whole-tree search.

No throwaway repositories created.
