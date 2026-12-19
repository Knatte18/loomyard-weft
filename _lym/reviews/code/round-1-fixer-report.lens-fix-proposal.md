```yaml
lens: fix-proposal
outcome: reported
```

Task: check, through the fix-proposal lens, the proposals the fixer carried out (F1–F6).

1. **LOW**, `internal/gatecli/ratchet.go`, `checkCosts` doc comment (F3): "is a cost finding for those measures" has no antecedent.
   - The preceding sentence is "It writes each costed package's cost into the result's record, with the findings and notices", which names no measures.
   - A reader can't tell which measures "those" are.
   - It should say "for its measures past their allowance in the run", as `budgetdoc.go` and the PATTERN bullet do.

2. **LOW**, `internal/gatecli/budget_test.go`, row "the same CPU time on a machine whose own baseline allows it passes", now measuring 8 (F1): "the same CPU time" reads as the wrong number.
   - The row directly above it is now the slack row, which measures 6.1.
   - The 8-second failing row it refers to sits one row further up.
   - Moving the septim row to directly after the "past its factor and slack … fails" row would fix it.
   - The number change itself is sound: neve allows 7, septim allows 10, and the row was red-checked.

3. **LOW**, `_lym/landing/summary.md`, design decisions (F5): the battencli case is now stated twice in adjacent bullets.
   - The new sentence says "The fifth, battencli's 2.9 s, still fails under it."
   - The next bullet says the 46.8 s against 29.2 s rise still fails.

I found no breakage from the F2, F4 or F6 proposals:
- No test or caller matches the replaced "again in its re-run" wording.
- The added slack clause holds no "; way forward: ", so `BudgetFindingLines` still cuts the line correctly.

Tool calls:
- One grep for `CostFindingLine`, the cost-line wording and "those measures" across `internal`, `pattern` and `cmd`. My context had no list of the line's callers or of tests that assert on it.
