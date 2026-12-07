```yaml
lens: fix-affected-set
outcome: reported
```

Task: check, through the fix-affected-set lens, that each finding's fix covers every member of its set.

Unchecked findings: none.

no findings

- F1, F2, F4: no old wording ("about 160", "under 1 s", "16.2", "9.7 s") is left in the study folder, the earlier study, the index or the change description.
- F3: each step and flow figure the report quotes has a column in `calls.tsv` that reproduces it.

Tool calls:
1. One grep of the study folder, the earlier report, `docs/research/README.md` and `_lym/landing/summary.md` for the old wordings, plus the index entry. My context did not show the index or a search across these sites.
