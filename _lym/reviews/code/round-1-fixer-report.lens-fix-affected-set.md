```yaml
lens: fix-affected-set
outcome: reported
```

Task: check, under fix-affected-set, that the fix covers every member of each set-shaped finding.

Findings left unchecked: none.

no findings

- F2/F3 (assertions the removed step held): the non-empty snapshot check, the pre-down late-child check, the snapshot-pids-gone loop and the late-pid read, parse and gone checks all have counterparts in the moved test.
- F4 (readers of `reapExitTimeout`): the new doc line is consistent with every Go reference the search returned.
- F1/F3 (sites naming the moved test or claiming unchanged assertions): no other stale site turned up in the searched `.go` and `.md` files.

Tool calls:
1. Grep for `reapExitTimeout|reap timeout`: my context showed only some of the reference sites (F4).
2. `git show 64ec72c01` on the old teardown test: my context lacked the removed step's full assertion list (F2).
3. Grep for the old and new test names, "assertions are the same" and `sleep 5`: my context lacked a repository-wide view of other sites making the claim (F1, F3).
