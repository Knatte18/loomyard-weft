```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set check of the F1–F3 fixes. Findings left unchecked: none.

no findings

- F1: the old step count and the misplaced-pair wording appear nowhere in the report, `_lym/landing/summary.md` or `docs/research/README.md`.
- F2: recomputed over `calls.tsv`, the largest pair gap is 3.5 (`internal/gatecli` tier2 pair 1), and both places now say 3.5.
- F3: the percentage bands now name all 15 "yes" rows of the Per package table.

Tool calls (no throwaway repositories created):
- `awk` over `calls.tsv` for pair load gaps: my context held only a few of its rows.
- `grep` over the report, summary and research README for twins of the changed claims: the README had not been read.
