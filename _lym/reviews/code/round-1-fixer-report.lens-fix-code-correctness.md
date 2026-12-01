```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code the fix added or changed. Two findings.

**1. MEDIUM: the circling assertion in `TestRiskBudget_ReachesEveryReaderOfTheCodeReviewBudget` does not pin the cap value** (`internal/loomcli/riskbudget_integration_test.go`, the `perchHardCap` block)

The expected hard cap of 4 equals the layered cap on this fixture. In the parent's red check, with the circling overlay disabled, `perchHardCap` still returned `4` via `review.hard_max_bounces`. Only the route-string check failed.

So a defect such as `return cfg.Caps(perch).Hard, riskRaise, nil` in the `riskRaise != ""` branch of `circling.go` passes the test, although F2 is about circling enforcing the wrong cap. Give the fixture a layered `code.hard_max_bounces` other than 4, or use a profile cap that differs. The wired segment's `HardMaxBounces != 4` has the same coincidence, but its `MaxBounces` 3 check still discriminates.

**2. MEDIUM: under `lym loom run`, the off check and the engine can read different budgets** (`landingdeps.go` `codeBudgetZero`, and the `internal/loomcli/doc.go` Risk budget paragraph)

`codeBudgetZero` re-ranks the committed change on every call. A `lym loom run` process keeps the Code-Review segment it wired at start, as the new doc text says.

- **Case:** the layered `code.max_bounces` is 0 and `gate.risk.high_profile` is `wide`. The run wires before any commit, so the engine has budget 0. A `core/` file is then committed during the same process.
- **Result:** `judgeFixerChange` (`internal/landingshed/parentalign.go:434-443`) gets `reviewOff == false` and returns nil because "a following review will see" the change. The wired engine runs no review, so the fixer change is neither capped nor reviewed. This is F1's failure surviving on this path.
- **Scope:** the stepped drive is consistent, because each later step wires afresh. The reverse direction (engine reviews, check says off) only over-enforces the caps.

The fix is to have the off check use the budget the process wired, or to re-wire. At the least, the doc and change description should name the gap.

No other defects found. I traced the failure paths of `withRiskBudget` and `committedTaskPaths`, the null, negative and non-integer inputs of `ApplyCodeBudget`, `Profiles.Block` and `Settings`, and the callers of the changed signatures.

Throwaway repositories created: none.

Tool calls (1 of 6):
- One `grep` of `judgeFixerChange` in `parentalign.go` and of the `CodeReviewOff` users: my context had only the review's description of how the off check is consumed.
