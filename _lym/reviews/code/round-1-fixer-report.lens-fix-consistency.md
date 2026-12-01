```yaml
lens: fix-consistency
outcome: reported
```

Task: check that the fix change set agrees with its surroundings (fix-consistency).

1. **MEDIUM**: the `internal/loomcli/doc.go` "Risk budget" paragraph, and the twin bullets in `_lym/landing/summary.md`.
   - **Summary:** under `lym loom run`, the off check and the engine can read different budgets, although the text says they read one.
   - **Evidence:** the doc says the full wiring and the landing's off check "read that budget", and also that "A `lym loom run` process keeps the budget it wired at its start". `codeBudgetZero` (`internal/loomcli/landingdeps.go`) ranks HEAD each time it is called, while `wire` ranks it once per process (`armAt`, `arm.go`).
   - **Case:** `lym loom run` starts on an empty change, so the engine holds the layered budget above 0. The run then commits only low-risk files under a `speed` low profile. Parent-Align reads the check as off and skips the over-cap check on the fixer change, although the engine ran Code-Review with the layered budget. This is F1's divergence in the other direction, for this drive mode.

2. **LOW**: the doc comment on `withHubRiskBudget` in `internal/loomcli/riskbudget.go`.
   - **Summary:** the comment is written in terms of another symbol, "is withRiskBudget under the gate config…".
   - **Evidence:** the code-quality rule "Self-contained" says a comment never describes its symbol in terms of another named symbol.

3. **LOW**: the `internal/runprofile/doc.go` sentence "A loom run reads the budget from the profile whenever it wires." (left unchanged).
   - **Summary:** wiring is no longer the only time the profile's budget is read.
   - **Evidence:** `codeBudgetZero` and `perchHardCap` now read it through `withHubRiskBudget`, and the `loomcli` doc was widened to name those readers while this twin was not.

Tool calls made: none.
