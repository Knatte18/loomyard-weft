```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the fix's changed code (F2–F13) by running concrete inputs through it.

**Finding 1 — MEDIUM**
- **Changed text:** the new wording "A re-run that fails, or leaves a stray file, fails the call as a failure of its own, even when it is stopped." It appears in the `budgetRerun` doc comment in `internal/gatecli/budget.go`, in `internal/gatecli/doc.go` (budget section) and in `_lym/landing/summary.md` (Judgment bullet).
- **Summary:** the sentence claims more than the code does. A stopped re-run fails the call only through its stray file.
- **Evidence:**
  - On the void path in `budgetRerun`, only `again.strayLine` is merged, and `again.record.ExitCode` and `again.failures` are dropped.
  - Take a re-run with `TimedOut: true` and `ExitCode: 1` and no stray line. It is the existing row "a re-run killed by the tier timeout leaves the first time standing". It gives `wantExit 1`, `wantBudgetOnly true`, `wantFailures 0`, so the re-run's failure does not fail the call.
  - The sentence "A re-run that fails … even when it is stopped" contradicts that row. It also contradicts the summary's own earlier line that a stopped re-run judges nothing and the first time stands.
- **Fix:** write "A re-run that fails, or any re-run that leaves a stray file, fails the call as a failure of its own." Drop "even when it is stopped".

**Checked, no finding:**
- **F3:** a re-run with exit 1 and a package-level `fail` event now merges the failure. `rerunTime` returns "it failed in the re-run", and `checkBudget` leaves `budgetOnly` false. `again.causes` already holds the stray line on the non-void path, so it is not added twice.
- **F4:** a stopped re-run with a stray line adds the line to `result.causes` and sets exit 1. Nothing else on that path appends the line.
- **F8:** the walk was cached replay, then start, then test passes, then `(cached)`, then pass. The held times are dropped. For a normal run they fold into `timing.tests` on the closing pass. The `start` event resets the held map, and a closing `fail` drops it.
- **F9:** a `.go` file whose directory has no cut part returns its own directory. A path cut at `testdata` still climbs. A root-level file gives `root`.
- **F5:** the mixed report gives `[{0 example.com/m/a TestA}], true`. A budget-only report still gives false because `namedTotal` is 0. A last block with no lines at all still refuses. A cause line still refuses, since it is not a test line.
- **F13:** `BudgetWayForward` has no other users, and the `shedengine` and `loomcli` hits are unrelated symbols.
- **F2:** the removed `Config.PackageBudget` method has no callers.
- **Tests:** every new or changed test row fails with its defect in place. The fixer's own red-checks show this, and so does the walk-through above.

Calls made:
- None. My context already held every changed file.
