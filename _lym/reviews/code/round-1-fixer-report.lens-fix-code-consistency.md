```yaml
lens: fix-code-consistency
outcome: reported
```

Task: fix-code-consistency check of the change set made for F1–F7.

Unchecked sets: none. I reran the searches for F2, F3, F4 and F5. F1's figures were checked against `lym gate report`. F6 and F7 are single sites.

no findings

Notes, not findings:
- `lym gate report`'s `latest` is hub-wide, and its tier 1 rows have changed since the fixer read them. They now show 4090 (`boardengine`), 5465 (`battencli`) and 7126 (`loomcli`), apparently from another tree without this change. The tier 2 rows still show the after figures in the summary's table (3259, 4318, 1535, 6283).
- `docs/research/git-call-census.md` states the one-fetch condition without `fetch.all` (the rank 1 row and the item "One fetch where one does"). That is the study's proposal text, so I did not count it as a stale sibling.
- The F5 search found no other production literal of the auto-gc pairs. The F2 search found force-push mentions of the template copy only in dated research reports.

Tool calls:
- grep for force-push mentions of the template copy in `pattern`, `docs` and `internal/hubforge`: F2's sibling set was not in context.
- grep for pre-commit and repository hook text in `internal/gitrepo`, `pattern` and `docs`: F3's twins were not in context.
- grep for `pruneTags` and one-fetch descriptions: F4's doc twins outside `gitrepo` were not in context.
- grep for auto-gc literals in non-test Go: rechecking F5's set.
- `lym gate report` plus grep of `_lym` for the earlier counts: checking F1's figures and where the "before" numbers come from.

No throwaway repository created.
