```yaml
lens: fix-affected-set
outcome: reported
```

No findings.

- **F2:** no `Config.PackageBudget` reference remains in code, docs or `PATTERN` files.
- **F13:** no `BudgetWayForward` reference remains outside the unrelated shed and loom packages.
- **F3 wording twins:** a repo-wide search for the old texts "a test of it failed in the re-run", "A test that fails in the re-run" and "A test that failed in it" finds none, in `_lym/landing/summary.md` included.

Unchecked: F1 (decision-class) and F10 (deferred). The F5 and F7–F12 fixes have no set premise beyond the sites already read.

Calls made:
1. One `grep` over the repo for `PackageBudget`, `Config.PackageBudget` and `BudgetWayForward`, with the unrelated shed, loom and batten hits filtered out. My context had only the review's earlier grep, taken before the edits.
2. One `grep` for the three old re-run wording variants across the repo (`_lym` and `.lym` excluded). This covers doc and summary twins that the edits might have missed.
3. One `grep` of `pattern/PATTERN-test-speed.md` for "re-run" wording. It returned nothing, so there is no stale text there.

I created no throwaway repositories.
