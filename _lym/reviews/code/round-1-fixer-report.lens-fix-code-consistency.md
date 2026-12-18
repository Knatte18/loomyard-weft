```yaml
lens: fix-code-consistency
outcome: reported
```

Task: consistency check of the F1 and F2 fixes.

Findings whose set I left unchecked: none.

no findings

- F1: the search for "twelve", "thirteen" and "anchored-push rows" over `internal/fabricengine`, `hubforge/doc.go`, the PATTERN file and the summary found only the rewritten summary line. No other copy of the tally remains there.
- F2: the search for claims that hubs or pairs come from a template found only the rewritten header. No `internal/fabricengine` test matched the searched direct hub builders, so "copies each test's hub from a hub template" agrees with those tests.

Tool calls:
1. Grep for row-count claims: my context did not cover the other docs and tests.
2. Grep for template-sourcing claims: my context did not hold the other file headers in the three packages, `doc.go` or the PATTERN file.
3. Grep for direct hub builders in `internal/fabricengine` tests: my context showed only the rig's own helpers and the copy and add call sites.
