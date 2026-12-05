```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the proposals the fixer carried out for F1, F2 and F3 (fix-proposal lens).

**Findings**

1. **LOW** — `codexengine.go:297` (`spec.ContextCap * autoCompactShareOfCap / 10`): nothing tests the F1 scaling, so dropping it breaks no test.
   - Evidence: the only test that touches `model_auto_compact_token_limit` is `command_test.go:35-36`, which builds `launchLine{autoCompactTokens: 90000}` directly, so it never runs the `Prepare` multiplication.
   - No codexengine test passes a `ContextCap` through `Prepare`. A revert to `spec.ContextCap` therefore leaves the codexengine tests green.
   - This is the whole behavioural change of F1. The reviewer said no test change was needed, but that holds only for the existing row, not for the new multiplication.
   - It is a gap on a single value, so the rubric counts it as a finding only if the break is critical. Here it silently ships the original Codex defect, so I rate it LOW.

2. **LOW** — `codexengine.go:297` and the constant's doc: the divisor `10` is a bare literal, while `autoCompactShareOfCap` is documented "in tenths".
   - Evidence: a change of the constant's unit, or a second use, would not keep the two in step.
   - Proposal consequence: the "tenths" meaning lives in a comment instead of the code.

**Proposals I tried to break and could not**

- F1 and the 90% limit: a cap below 2 tokens would integer-divide to 0 and leave Codex's default.
  - No caller produces such a cap, and `spec.go:277` already guards negatives. This is misuse, so not a finding.
- The F1 wording: `spec.go:77-79` ("the provider compacts the session before its context grows past it") and `piecer.go:47` and `:210` stay true on Codex now, so there is no sibling contradiction.
- F2: the added overview sentence matches `claudeengine.go:223-224` (floor 100k) and `command.go:127` (the setting name).
  - "Codex passes a compaction limit below the cap" matches the new code.
- F3: the merged table keeps all four prior behaviours (advisor absent, advisor set, cap at floor, cap below floor).
  - The fixer's red-check run failed on exactly the two cap rows with the floor check and the key write broken. The advisor key assertions are the unchanged shape.
  - A row with both an advisor and a cap is absent, but the two settings keys are independent writes, so that is not a gap.

**Tool calls (1 of 6)**
- `grep` for `ContextCap`, `model_auto_compact_token_limit` and `autoCompactTokens` across `internal` outside `claudeengine`: to find any codexengine test of the `Prepare`-level scaling, which my context lacked.

No throwaway repositories created.
