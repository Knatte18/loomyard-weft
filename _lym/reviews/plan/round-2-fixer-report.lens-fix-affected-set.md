```yaml
lens: fix-affected-set
outcome: reported
```

Task: lens fix-affected-set. I re-checked the set behind F3, meaning the comparison forms the match rules let through, against the reworded bound in card 9.

Findings I left unchecked: none (the review has one finding, F3).

- **LOW** — `_lym/plan/09-autonomy-table-pattern.md`, the reworded bound sentence ("a comparison of two level-typed variables, of any constant other than the level constants the first match form lists, … or of a level string literal with an operand not named for a level, is held by review").
  The reworded bound still leaves out one form the match rules let through.
  It covers what `==`, `!=` and `switch` let through, but not what the third match form lets through.
  That form catches `slices.Contains` or `slices.Index` only "whose list is a composite literal holding one of the level constants above".
  So a composite literal of level string literals, such as `slices.Contains([]string{"full", "halts"}, x)`, matches no rule.
  So does a composite literal of package-local constants.
  The bound does not say that review holds either case.
  Evidence: card 9's third match form (Intent, the `slices.Contains` bullet).
  A grep of production Go files found `internal/gitrepo/treepack.go:223`, `slices.Contains([]string{"false", "no", "off", "0"}, strings.ToLower(value))`.
  That is a literal list holding level spellings (`false`, `off`), and the scan would pass it without a word.
  It is a git-config boolean, not a level comparison, so nothing breaks today.
  The bound is still incomplete for this form.
  Possible change: add "or a `slices.Contains` or `slices.Index` over a composite literal holding none of those constants" to the bound.

Tool calls:
1. Grep of production Go files under `internal` and `cmd` for `slices.Contains`/`slices.Index` over composite literals naming level words. My context had only the card's text, not the production code, so I could not check this form against real sites without it.

I created no throwaway repositories.
