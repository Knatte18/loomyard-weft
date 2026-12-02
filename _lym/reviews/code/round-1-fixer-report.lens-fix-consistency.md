```yaml
lens: fix-consistency
outcome: reported
```

Task: check the fix set through the fix-consistency lens, meaning twins and cross-references left stale.

1. **LOW** — `internal/gateslot/runlog.go:618-621`, the `FailedTests` doc comment.
   - Summary: the comment still lists what makes `FailedTests` return false, and says nothing of the new rule that budget finding lines are passed over. A reader would expect a mixed report to give false.
   - Evidence: the code now has a case that skips lines opening with `budgetFindingPrefix`. The doc says "So do a cause line such as a timeout…" with no exception for a finding line. The twin `NamedFailedTests` says it "passes over every other line". Stating the rule once in `FailedTests` would fix it.

2. **LOW** — `_lym/landing/summary.md:77-79`, the design decision on the tier0 judgment test.
   - Summary: it lists the covered rows as "a re-run with a failing test". The round added two rows, a package-level re-run failure and a stopped re-run that left a stray file. It also added the `othersStand` check through `report`. The list is now incomplete.
   - Evidence: the new rows are in `budget_test.go`.

3. **Checked, no finding.**
   - `reportFailureLine` and `reportedFailure` need a `:` suffix, and a finding line never ends with a colon, so the twin readers `TierRunFailures`, `TierFailureNames` and `ReportedFailures` are not misled by finding lines.
   - The literal "it failed in the re-run" is changed in `budget.go` and in both test rows. Nothing else in `.go`, `.md` or `.yaml` held the old wording.
   - `budgetWayForward` has no other reader, since the `BudgetWayForward` hits elsewhere belong to unrelated shed code.
   - `Config.PackageBudget` is gone from `doc.go` and `summary.md`.
   - The re-run wording in `internal/gatecli/doc.go` and `summary.md` now matches.

Further tool calls (1):
- One Bash call to grep the old wording across the tree, and to read the twin readers in `runlog.go` (`ReportedFailures`, `reportedFailure`, `TierRunFailures`). My context did not hold those parts of the file or a tree-wide search.

No throwaway repositories created.
