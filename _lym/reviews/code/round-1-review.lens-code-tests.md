```yaml
lens: code-tests
outcome: reported
```

Task: the code-tests lens on the `tapestry.plan.lenses` opening diff.

Critical behaviours and the tests that pin them:

1. **`tapestry.plan.lenses` is open to the local layer (`CategoryNone`).** `TestModules_EveryTemplateKeyClassified` pins it: `internal/configreg/configreg_test.go:254` drops `plan.lenses` from tapestry's `wantLocalDenied`, so the test fails if the key goes back to guard. `TestModules_LocalLayerRefusals` (`configreg_test.go:408`) pins it through the real `configengine.Layers` load, with the row `plan: {lenses: ""}` set to allowed. That row replaces the old refusal row in the same table; it is not a new test.
2. **`tapestry.plan.reviewer_fan`, `tapestry.plan.fixer_fan` and `tapestry.plan.auto_accept` stay barred.** The same `wantLocalDenied` entry pins them (`configreg_test.go:254`), and the `plan.reviewer_fan` refusal row (`configreg_test.go:409`) is unchanged.
3. **`loom.discussion.lenses` stays guard.** The `discussion.lenses` refusal row (`configreg_test.go:407`) and `discussion.lenses` in loom's `wantLocalDenied` (`configreg_test.go:253`) pin it. Both are unchanged.
4. **An empty `tapestry.plan.lenses` gives a plan with no forks and no fork authorization.** Two tests pin it, and the diff leaves both unchanged:
   - `internal/loomengine/plan_test.go` runs `PlanTable` with and without the key (the `planTableConfig` helper, around line 42–51).
   - `internal/shedrecipe/entries_planwrite_test.go:423` drives `planLensesSet` through `tt.lenses`.
5. **A fan that `lenses.yaml` does not define is refused, naming the key.** This check happens at Plan-Write, not at load. The rows at `internal/loomengine/plan_test.go:529-532` pin it ("lens fan missing from lenses.yaml and the template" and the others). Nothing pins a refusal at load time, because the diff adds no load-time check. Whether there should be one is not this lens's question.

Findings: none.
- The diff adds no new test function, and it changes only rows and entries of existing table-driven tests, so there is no redundant or narrow-test finding.
- No assertion was widened beyond what opening this key needs. The refusal row becomes an accepted row for the key that is now open. The other tapestry refusal row, `plan.reviewer_fan`, still checks the closed fan key.

I made no tool calls and created no throwaway repositories.
