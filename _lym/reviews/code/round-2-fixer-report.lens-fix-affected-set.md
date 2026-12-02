```yaml
lens: fix-affected-set
outcome: reported
```

Task: check that the fix to F1 (a set premise: the range carries no `Pattern-Departure` trailer) covers every member.

No findings.

F1 is the only finding with a set premise. Its search is `git log 0cd956d94..HEAD --grep='^Pattern-Departure: PATTERN-config-layers'`. It now returns exactly one commit, `f7c47a891`, an empty commit with no file changes. That is the one departure the review names: the migration in `migrateRetiredAccounts`.

Unchecked: nothing. The review has no other set-premise finding. The prior findings are all resolved.

Tool calls:
1. `git log 0cd956d94..HEAD --grep=...` plus `git diff --stat HEAD~1 HEAD`: reran F1's search over the range. My context did not hold the range's log after the fixer's commit.

No throwaway repository created.
