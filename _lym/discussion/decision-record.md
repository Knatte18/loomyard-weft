## Goal

```markdown
Imported from [issue #514](https://github.com/Knatte18/loomyard/issues/514).

## What happened

A run halted `blocked` at `Code-Burler-Fix` (anomaly `escalation-to-human`) in round 1, and again in round 2,
on a cost-baseline finding in `internal/landingshed` measured on a branch that lacked the landings which set that baseline.
The halt reason says:

> The verify command's only failures are test packages over their time budget or their cost baseline: github.com/Knatte18/loomyard/internal/landingshed; the change under test edits the test or fixture files of github.com/Knatte18/loomyard/internal/landingshed; the branch lacks the landings that set the cost baselines of github.com/Knatte18/loomyard/internal/landingshed

> tier1 github.com/Knatte18/loomyard/internal/landingshed rose past its cost baseline on septim in its run, and its re-run measured every rise past its allowance again: processes 1534, 34 past the 1500 a baseline of 1250 allows, git calls 1534, 34 past the 1500 a baseline ....

> No rerun or fixer mends it, so the run stops here; way forward: send the run back to merge its parent branch, which holds the landings that set the cost baselines of github.com/Knatte18/loomyard/internal/landingshed, then resume it

Round 1 reported the same with 1535 processes and git calls.

## Why it is abnormal

The gate judges a branch against a baseline set by commits the branch does not have, so the finding may not be the change's own growth.
lym names the remedy itself (merge the parent branch) but stops the run for someone to carry it out.
The notes do not show whether a merge was attempted between the two halts.

## What main does today

Commit `ffbdc9460` makes a budget-only finding name the merge of the parent branch as its way forward
(`Result.BudgetBaselinesBehind`, `internal/verifytree/verify.go`).
The run's verify sites still halt on it.
Its design decision stands: the gate does not merge, and does not judge against the merge base's baseline.

## What to do

Have the run, when a verify step of its own ends budget-only with `BudgetBaselinesBehind` set,
merge the parent branch and run the gate again itself before it halts.
Halt as today when the finding still stands after the merge, or when the merge does not succeed.

Provenance: `test-growth-guard/loom-halt.md`, `test-growth-guard/loom-halt-2.md`
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - merge-advice-after-merge (class design, severity MEDIUM, open in rounds 1)
  - paused-lock-wait-halt-untrue (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

## Rulings

<!-- lym:ruling parent-a14253 -->
- Ruled by parent on 2026-12-20, on finding F1: Option A: conflict-free-only parent merge (a conflict aborts and halts) at the webster run gate and weaver plan verify; the weaver batch gate and PR-Review head check keep halting
<!-- /lym:ruling parent-a14253 -->
