```yaml
lens: fix-affected-set
outcome: reported
```

Task: check that this round's fix covers every member of each set-shaped finding.

Unchecked findings: none. F10 and F11 are single sites. F2, F3, F8 and F9 list their own members, and I checked them against the edits shown in context without a new search.

no findings

- F1: no description of the queue guard still says "run agent". `MoveInQueue` has no caller I saw beyond the CLI verb.
- F4: batch upsert patches the existing entry, so it keeps the stamp. `convertRunEntry` turns the entry into a project, which takes no queue place.
- F5, F6, F7: I found no queue description, or doc of the `after` and `q<n>` columns, left stale by the change.

Tool calls (5 of 6):
1. Grep for queue statements across the repo: context held only the files the fixer opened.
2. Grep for descriptions of the compact list columns: no repo-wide search for them was in context.
3. Grep for entry-building sites in `boardengine`: context showed only the merge and upsert paths.
4. Read of `convertRunEntry` in `raddlefile.go` and the batch upsert in `store.go`: neither body was in context.
5. Grep for guard and queue-order descriptions: no search for those phrases was in context.
