```yaml
lens: fix-code-correctness
outcome: reported
```

Task: correctness check of the F1 fix (commit `de9176cde`).

no findings

What I traced:
- **First pass:** with `n` recorded Stucks, the row commits `n+1` and returns Stuck. The Stuck routes only once the history holds `n+1`.
- **Failures:** a `PlanGate`, `StuckCount` or commit error, or an ended context, appends no history entry, so the Stuck is returned again. A failed status write does the same.
- **Count:** history is only appended to or folded, and folds are counted through `Repeats`. `Dependency-Await` has `on_done` and `on_reroute` but no `on_stuck`, so the over-cap Stuck blocks at the row and is recorded as its own Stuck.
- **No other Stuck in between:** after the stamp the record is `Merged`, so no other Stuck of the row can be recorded before the over-cap one.
- **Callers and tests:** the grep output in the context shows both callers of `dependencyAwaitDeps`, and both are updated. `wiring.go` passes the same `c.runID` that the shed's `StatusPath` uses. The red-check output shows the crash row and the count test failing with the code broken.

Tool calls: one grep for code that truncates or rewrites history, plus the `Dependency-Await` row in `contracts/recipes/jacquard-recipe.yaml`; neither was in my context.
