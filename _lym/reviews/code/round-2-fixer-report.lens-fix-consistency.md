```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of the F1 change set.

no findings

The changed behaviour (a `rerun-void` notice instead of a finding when neither machine can run the re-run) agrees across the places I compared:
- the `judgeBudget`, `measurement`, `rerunOnFarm` and `farmUnconfirmedCause` comments
- the `BudgetFinding`, `BudgetNotice` and kind docs in `budgetrecord.go`
- `noticeLine`
- the `internal/gatecli/doc.go` budget section
- `docs/gate-farm.md`
- the change description
- the new `fallbackCases` rows and fields

I saw no stale twin elsewhere.

Tool calls:
- One `git grep` over non-test files for budget re-run and notice record wording, excluding `docs/research`, `docs/benchmarks`, `budget.go` and `farmroute.go`. My context lacked a search for the "budget re-run" phrasing and JSON keys across all file types.

I created no throwaway repository.
