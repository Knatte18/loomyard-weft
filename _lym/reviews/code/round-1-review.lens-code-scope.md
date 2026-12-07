```yaml
lens: code-scope
outcome: reported
```

Task: map the diff's changes to the board entry's goal points (code-scope lens).

**Goal points** (the record has no `Added after Discussion` entries)
- G1: give the `Code-Burler-Fix` `stuck` outcome a reason that names the gate failure and its log.
- G2: carry that reason into the `Code-Bouncer` halt.
- G3: the board entry's "Why it is abnormal" says "Round producer returned no report" misleads, because the fixer wrote its report and the failed gate set it aside. It sits outside "What to do", but it is part of the entry body that sets the scope.

**Per change**
- C1, routed Stuck arm (`internal/shedengine/run.go:449-462`): the history entry now keeps `Reason`, and `StepResult.Reason` carries it when the run stays running. Traces to G1. The adapter already returned the reason through `gateFailedReason` (`internal/shedadapters/burlerfix.go:404`, `gateattempts.go`), and the engine dropped it. That drop is why the step log showed `reason=""`.
- C2, `routedInCause` and the budget-halt reason (`run.go:442`, `run.go:776-791`): traces to G2.
- C3, comments (`run.go:28-33` `ReasonBounceBudgetExhausted`, `run.go:125` `StepResult.Reason`, `status.go` `HistoryEntry.Reason`, `doc.go`): forced by C1 and C2, whose documented contracts they update.
- C4, tests: `TestRun_BudgetHaltNamesTheStuckThatRoutedThere` is forced by C1 and C2. The rename and rewrite of `TestStep_StuckReasonIgnoredWhenBouncing` into `TestStep_BouncingStuckKeepsItsReasonOutOfTheError` is forced by C1, since the old test pinned the dropping C1 removes.
- C5, bouncer re-bounce reason and log wording (`internal/shedadapters/bouncer.go:571,575`): traces to G3.
- C6, the bouncer test's expected string (`bouncer_seed_test.go:406`): forced by C5.

**Per goal point**
- G1: C1, with C3 and C4.
- G2: C2, with C3 and C4.
- G3: C5, with C6.

No hunk lacks a trace, and every goal point has a change that builds it. The range's one commit carries no `Pattern-Departure:` trailer, and none is needed.

**Findings**
None.

Tool calls: none; my inherited context held the diff, the record and the code.
Throwaway repositories created: none.
