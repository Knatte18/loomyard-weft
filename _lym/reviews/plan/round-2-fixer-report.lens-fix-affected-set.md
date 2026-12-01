```yaml
lens: fix-affected-set
outcome: reported
```

Task: check that the F18 and F19 fixes reach every member of the sets those findings' searches cover.

Findings I left unchecked: none.

No findings.

- F18 set (`lym gate test` measuring commands in the plan): card 11 line 13 has the only one, and it now carries `--no-carry`. No other card runs a measuring gate command.
- F19 set (refusal rows in `TestAnchorChange`, `internal/fabricengine/anchorchange_integration_test.go:318-420`): every row is covered.
  - Wording kept, as F19 asked: reserved segment, empty own marker, held lock of a live change, held lock beside a dead process's record.
  - Wording dropped, as the review allows: held lock with no record, killed run's record.
  - Unchanged: validator, link, the two untracked-directory rows, real wired name.
  - The restore-failure re-run (line 617, `by hand`) keeps its wording.
- No other plan card refers to `TestAnchorChange`'s rows. Card 3's empty-marker lines are about `TestCheckout`/`TestReconcile` and core rows, not this test.

Tool calls:
1. Grepped `_lym/plan` for `gate test` and listed `TestAnchorChange`'s row names and wants (lines 300-420). My context held only the grep hits, not each row's assertions.
2. Grepped the plan for empty-marker, held-lock and tier1 mentions, to find copies of the changed text in other cards.
3. Grepped the plan for `TestAnchorChange` outside card 4, to find cross-references to its rows.
