```yaml
lens: code-scope
outcome: reported
```

Lens code-scope: tracing each change in the diff to the Goal points of the decision record. The record has no `Added after Discussion` entries and an empty `## Decisions`.

**Decisions (Goal points of the board entry), and the changes that build them**

- **G1 (#499), route a budget-only gate failure straight to the halt, not through Code-Burler-Review and Code-Burler-Fix.**
  - No change in this diff builds it.
  - Existing code covers it:
    - `internal/loomshed/verifygate.go:255` marks a budget-only verify result `Terminal`.
    - `internal/shedadapters/burlerfix.go:543` (`haltOnTerminalGate`, from ae6031ec5) halts the fix row on a terminal gate.
    - darn-recipe.yaml:22 shows Darn-Write has no `on_stuck`.
  - Covered.
- **G2 (#499), do not block landing on packages whose files the run did not change.**
  - No change in this diff builds it.
  - Existing code covers it:
    - `internal/gatecli/budget.go:132` (`judgeBudget`, case `!touched[pkg]`) turns an untouched package into a notice.
    - `internal/gatecli/budgetdoc.go:74` states the same for an untouched package past its baseline.
  - Covered.
- **G3 (#506), stop at the first sighting of a budget-only failure with one halt kind, before any bounce or review round is spent.**
  - No change in this diff builds it.
  - The stop at first sighting exists: Darn-Write's verify is terminal with no `on_stuck`, and the Code-Burler-Fix halt comes from ae6031ec5.
  - The halt kind still depends on where the failure shows up:
    - the fix row halts through `Stuck` with `Halt: true` (`internal/shedadapters/burlerfix.go:564`);
    - Finalize halts with `HaltBudgetOnly` = "budget-only" (`internal/landingshed/handback.go:43`).
  - A run still halts only once on the cause, so I read the ask as met.
  - The words "one halt kind" are not met across sites. I raise that as a LOW finding below, not a missing change.
- **G4 (#506), leave the fixer-report rewrite demand out of a failure no fixer repairs.**
  - Built by the `repairReportBeforeGate` change in `internal/burlerengine/engine.go`.
  - Its test is the new terminal-stop case in `internal/burlerengine/fix_test.go`.
- **G5 (#506), make the Finalize way forward name the verb that returns the run.**
  - Built by the changes to `verifyGate.verdict` and the new `gotoResumeStep` in `internal/landingshed/verifygate.go`.
  - Also by `BudgetAdviceReturning` in `internal/verifytree/verify.go`.
  - The new expected substring in the `verifygate_test.go` case checks it.

**Changes in the diff, and what they trace to**

- C1, `engine.go`: `repairReportBeforeGate` returns a terminal result unchanged, and its doc comment says so. Traces to G4.
- C2, `fix_test.go`: the terminal-stop assertion. Forced by C1.
- C3, `verify.go`: `BudgetAdviceReturning`, with `BudgetAdvice` now delegating to it. Forced by C4.
- C4, `verifygate.go`: `verdict` uses `BudgetAdviceReturning(gotoResumeStep(producer))`; adds `gotoResumeStep` and updates the doc comment. Traces to G5.
- C5, `verifygate_test.go`: the new expected substring. Forced by C4.
- C6, `landingshed/doc.go`: one added line describing the way forward. Forced by C4, since that paragraph describes the budget halt.

No change goes beyond the scope; there is no unrequested-scope finding.

**Findings**

1. LOW · class `scope` · `internal/shedadapters/burlerfix.go:549`
   - Summary: G3 asks for "one halt kind", but a budget-only stop at Code-Burler-Fix still halts through a generic `Stuck` halt, while at Finalize it halts with landing kind `budget-only`.
   - The diff unifies neither, and the change description says G3 is already done without addressing the kind.
   - Evidence: `internal/shedadapters/burlerfix.go:564` returns `shedengine.Stuck` with `Halt: true`; `internal/landingshed/handback.go:43` has `HaltBudgetOnly HaltKind = "budget-only"`.
   - Severity is low because each run now halts once, at its first sighting, which was the substance of the ask.

Tool calls:
1. Grepped `internal/gatecli` for `judgeBudget`, `checkCosts` and the touched-package logic, and read `burlerfix.go` `haltOnTerminalGate` and `landingshed` `HaltBudgetOnly`. My context lacked how G2 is covered and what halt kind each site uses.

I created no throwaway repository.
