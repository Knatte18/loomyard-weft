```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set check of the F1 fix.

**Unchecked findings:** none. F1 is the only finding, and I reran its search.

**Findings**

1. **MEDIUM**: `internal/gatecli/farmroute.go#rerunOnFarm` (its early return `if again.fallback == "" { return again, "" }`), and the new `farmUnconfirmed` path that only `farmUnconfirmedCause` reaches.
   - **Summary:** a budget re-run the farm could not run, but that does not come back as `fallback`, is never tried locally and still files the unconfirmed farm time as a finding.
   - **Evidence:** in `internal/gatecli/farmattempt.go:543-565`, `finished && result.Refusal != ""` gives `noVerdict = "the farm could not run it: " + result.Refusal`, and `finished && result.LowFreeSpace` gives "the farm ran short of free space during the run". Neither sets `fallback`. `farmattempt.go:445` and `:493` return `refusal` instead, documented at `:413` as "the tier runs on neither machine".
   - **Effect:** all of these return from `rerunOnFarm` with an empty cause. `budgetRerunVoid` then answers "it could not run: …" or "it had no verdict", `farmUnconfirmed` stays false, and `judgeBudget` appends the finding.
   - **Scope:** F1 as worded covers a farm refusal followed by a local re-run that cannot run, and the fix covers that. This behaviour predates the fix, which did not make it worse. It matters only if the requirement "never let an unconfirmed farm time stand as a budget finding" is read to include a farm-side refusal that arrives as a run result. The same attempt-level outcomes (no verdict, low free space) do get a local rerun through `farmRerunCause`.

The other members are covered:
- **Local-side causes:** a failed acquire, cancellation, a refused build, a failed build and a refused local attempt all go through the `farmUnconfirmedCause` prefix.
- **Notice kinds:** `noticeLine` handles `BudgetNoticeRerunVoid`. The report's only filter on kind is for `droppable`.
- **"Time stands" text:** the `git grep` showed `budget.go:100-101`, `doc.go:570` and the `budgetrecord.go` type comment. The first and third state the exception, and `doc.go` states it just above line 570.

**Tool calls**
- `sed`/`grep` on `farmattempt.go`: my context lacked the code that sets `fallback`, `refusal` and `noVerdict` on a farm run.
- `git grep` with a `:!_lym` pathspec: a repository-wide search for stale "time stands" and notice-kind sites, since the earlier search covered only some directories. It failed on the pathspec.
- `git grep` rerun plus `sed` on `farmattempt.go:543-565`: the same search, and the verdict switch that the first call did not show.

I created no throwaway repositories.
