```yaml
lens: fix-consistency
outcome: reported
```

Task: check that card 8's change set in `_lym/plan/08-gitshim-run.md` agrees with its surroundings.

no findings

- **Card 8:** the Create, Edit and Uses lists, the Run paragraph, the guard-allowlist paragraph, the Test paragraph and the ImpactSummary agree with each other.
- **Other cards, overview and decision record:** my greps found no twin of the old `TestMain` or allowlist text left unchanged.

Calls:
- `grep` over the other plan cards for `TestMain`, `tmuxkit` and the allowlist names, because I had not seen those cards.
- `git log` on `internal/gitshim/testmain_test.go` plus a `grep` of `_lym/discussion` and the overview. The log confirms card 7 created the file (`eb8ffa988`), and my context showed neither the file's history nor the decision record.
