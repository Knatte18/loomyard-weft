```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the fix's code changes for correctness (fix-code-correctness lens).

The production Go changes are comment-only, so this covers the restored tests. I found no `BLOCKING` or `MEDIUM` finding: no wrong result, broken caller or test that passes with its covered defect in place.

1. **LOW.** `internal/loomcli/wiringfamily_pairbudget_test.go`, the `want` closure in `wiringRiskBudgetFollowsTheChange`: its failure message prints a pointer instead of the soft cap.
   - `got.Code.MaxBounces` is a `*int` formatted with `%v`.
   - The red-check output shows it: `code budget 0x9b8046ac588, 3, &lt;nil&gt;; want 0, 1, nil`.

2. **LOW.** Same function, comment `// layered holds a budget no profile above holds.`: nothing named `layered` exists there. The 2/3 budget is built inside the `budget` closure.

3. **LOW.** The header of `wiringfamily_pairbudget_test.go` says its steps "run in order on the pair hub copy the test hands them". `wiringRiskBudgetFollowsTheChange` takes no hub and makes its own copy with `wiringPairHub(t)`.

4. **LOW.** The doc comment of `TestWiring_SeamsReadConfigAndRecordsOverAPairHub` says only "The owner verdict step takes a hub of its own". The restored `RiskBudgetFollowsTheTaskChange` step does too.

Tool calls: none.
