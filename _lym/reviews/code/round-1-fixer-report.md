---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
---

# Fixer report, code round 1

## Changes

- **F1** (`3e56a6073`): the septim row in `internal/gatecli/budget_test.go` measures 8 CPU seconds.
  Red-checked: with the CPU baseline lookup in `overruns` forced to `neve`, `TestBudgetJudgment/the_same_CPU_time_on_a_machine_whose_own_baseline_allows_it_passes` ran and failed with `a budget re-run of [...] ran; want none`.
  The break is restored and the tree was clean afterwards.
- **F2** (`ced50af2d`): a repeated finding now reads `in its run, and its re-run measured every rise past its allowance again`, so it no longer places the re-run on the first run's host.
- **F3** (`ced50af2d`): `pattern/PATTERN-test-speed.md`, the `checkCosts` doc comment and the cost ratchet section of `internal/gatecli/budgetdoc.go` state the one-run finding rule.
  `budgetdoc.go` made the same both-runs claim and was not named by the review.
- **F4** (`ced50af2d`): `CostFindingLine` adds `, the CPU allowance holding 1s of slack for noise` when a rise is in CPU time.
  The measure name and the slack moved from `gatecli` to `gateslot` as `CPUMeasure` and `CPUSlackSeconds`, so the line renders the slack from the constant the ratchet applies.
  The line is wording a person reads, so it has no test.
- **F5** (`_lym/landing/summary.md`): the bullet says four of the five overshoots were 0.1 to 0.4 s, and the next bullet names battencli's as the fifth, which still fails.
  The claims that the slack was all that was missing, and that the hosts were not loaded, are gone.
- **F6** (`_lym/landing/summary.md`): the blast radius is `gate`.
  The summary's quote of the finding line follows F2 and F4.
  `lym loom validate-description` passes.
- **Self-check follow-ups** (`ca37f9084`): the `checkCosts` doc names the measures, the septim row sits directly after the failing row it refers to, and the summary no longer claims a both-runs rule.
  The row's assertions did not change in the move, so it was not red-checked again.

## Self-check

All three forks returned a report.

- fix-code-correctness: no findings.
- fix-code-consistency, LOW, the summary still said a finding is for measures past their allowance in both runs: fixed.
- fix-proposal, LOW, "those measures" in the `checkCosts` doc had no antecedent: fixed.
- fix-proposal, LOW, "the same CPU time" in the septim row followed a row measuring 6.1: fixed.
- fix-proposal, LOW, the battencli case was stated twice in the summary: fixed.

## Disputed

## Deferred

## Handed to the parent

## Rulings
