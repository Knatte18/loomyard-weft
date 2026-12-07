```yaml
lens: fix-affected-set
outcome: reported
```

Task: affected-set check of the fix (every site under F5's and F1's keys).

Unchecked findings: none. F2, F3 and F4 are resolved prior findings, not findings of this round.

no findings

- F5: no stale after figure, `fe0fd7b34`, `69.0 s` or "changes docs alone" sentence remains in `docs/research/README.md`, the study directory or `_lym/landing`.
- F1: the sites that mention the crash agree with the added sentence. `summary.md` lines 65 and 69 report particular past calls where the second run crashed, and the new sentence under them says the first can crash too.

Tool calls (no throwaway repositories created):
- grep of `docs` and `_lym/landing` for the old figures and commit: my context held only the three edited sites, not whether others existed. The output was too large because unrelated files matched.
- grep for crash wording in `docs`, `_lym/landing` and `internal/gatecli`: to find every site describing which farm run crashes.
- narrower grep of the study, its index and `_lym/landing`: the first search's output was truncated.
