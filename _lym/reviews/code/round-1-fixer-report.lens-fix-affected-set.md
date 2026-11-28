```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set check, rerunning the search behind F1, F2 and F3.

Findings left unchecked: none.

no findings

- F1 (cost-cell citations): the search found no other example or prose citing a tapestry cell that holds a discussed run. The remaining hits state the grouping rule or the intentionally empty cell.
- F2 (default-selection prose): the only hit for the old two-recipe wording is `internal/loomcli/arm.go:431`, which is about halt routing, not tokencount's selection. The search was line-based, so wording wrapped across two lines would not show.
- F3 (blast radius): every code area in `main...HEAD` (battencli, the loomcli arbiter prompt, reportengine and tokencount) is named in the new blast radius. The other changed files are docs and a spec.
- The extra `docs/overview.md:873` recipe list matches `runRecipes` (`internal/reportengine/runs.go:27`).

Tool calls:
- `git grep` for tapestry-cell and stored-record citations: my context's F1 search covered only some directories.
- `git grep` for the old default-selection wording across the repo: the earlier search was an exact phrase run before the edits.
- `git diff --stat main...HEAD`: my context had the commit subjects but not the changed file set.
- `git grep` for recipe names in reportcli, reportengine and tokencount: I needed to confirm the report-side recipe sets against the new overview line.
