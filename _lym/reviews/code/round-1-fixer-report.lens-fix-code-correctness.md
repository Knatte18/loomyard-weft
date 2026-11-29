```yaml
lens: fix-code-correctness
outcome: reported
```

Task: correctness check of the fix change set (fix-code-correctness lens).

I ran no tool calls and found nothing BLOCKING.

1. **MEDIUM.** Changed text: `internal/shedarbiter/budget.go` `withdrawClosedDecision` and the `Deps.WithdrawCirclingDecision` comment in `call.go`.
   - Summary: the comment says withdrawal happens "only for a decision at a budget escalation that the budget rules close", but the code does not hold that bound.
   - Evidence: `withdrawClosedDecision` acts whenever `budgetPrecondition() != ""`. That is also true when `budgetFacts()` errors, and `budgetFacts()` returns the error before it checks `facts.Cause != EscalationBudget`.
   - Concrete case: an agent hand-on at a `circling` or `decision` escalation, where reading the escalation record fails transiently and `PendingCirclingDecision` then succeeds. A decision the budget rules never governed is archived.
   - The function's own doc mentions the unread-facts case; the `Deps` comment does not.

2. **LOW.** Changed text: `internal/loomcli/circling.go` `preRun` autonomy seam (fail closed).
   - Summary: when the level does not read, both refusals still state that the run's `beam.autonomy` "is unattended".
   - Evidence: the seam returns `AutonomyUnattended` for `!read`. `circlingVerb` and `finalizeCirclingVerb` format "and the run's %s is unattended". Only the way-forward clause was reworded ("reads as a level other than unattended"), so an operator whose level is unreadable is told a value that was never read.

3. **LOW.** Changed text: the `!read` branches in `internal/loomcli/wiring.go` `Env.Unattended` and `circling.go` `preRun`.
   - Summary: no test fails if either branch goes back to `hubgeom.Autonomy`, which fails open (the F4 defect).
   - Evidence: the circling tests fake `deps.autonomy`. The new `TestNewReaders_ReadTheTaskWorktree` drives only `arbiterstop.NewReaders`, which F4 left reading `false` on a failed read.
   - F13's premise also named these two production readers, and they remain undriven.

Traced with no finding:
- the hand-on paths into `withdrawClosedDecision`, including the settled-attempt guard and a nil seam in batten deps;
- `arbiterVerb`'s note filing;
- the `liveRedDetail` / `escalateRecording` split;
- the `*bool` escalation marks;
- the `RuleBudget` ordering;
- the new F8, F11 and F1 test rows.

Tool calls: none.
