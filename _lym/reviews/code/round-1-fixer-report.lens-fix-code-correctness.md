```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the fix change set for code correctness (fix-code-correctness lens).

no findings

- **`CostFindingLine`:** I traced a CPU rise with git calls, a git-only rise, a re-run that judged no cost, and a CPU time cut as loaded.
  Each line matches what `confirmed` leaves in `Rises` and `Repeated`.
  The inserted slack clause holds no `; way forward: `, so `BudgetFindingLines` still cuts the line.
- **Constants:** `CPUMeasure` and `CPUSlackSeconds` replace the `gatecli` constants at the same values. The gate over both packages passed on the fixed tree.
- **F1 row:** with the host lookup forced to `neve` it failed, and the break was restored to a clean tree.
- **Old wording:** the fixer's earlier search showed no test asserting the old sample wording.

Tool calls made: none.
