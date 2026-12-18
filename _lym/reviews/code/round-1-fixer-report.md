---
dispositions:
  - id: F1
    disposition: fixed
  - id: F3
    disposition: fixed
---

## Changes

- **F1** (`9464a4806`): `wiringHardenerRecipe` in `internal/loomcli/wiringfamily_pairbudget_test.go` commits `tools/h.go` on the pair and asserts the scoped `harden-burler-fix` call again.
  The two facts the finding named as unverified hold:
  - Red check: with the hardener branch of `recipeTrees` disabled, `HardenerRecipeWiresItsSettings` ran on tier 1 and failed with `VerifyTreeScope(harden-burler-fix) = "", false, <nil>`.
    The break is restored and `git diff` was empty afterwards.
  - The extra file leaves the later steps passing: the tier 1 run of `./internal/loomcli` passed.
- **F3** (`11462b6eb`): `internal/loomcli/pawlwiring.go` names the parent ref through `loomcore.LocalBranchRef`.

Gates: `lym gate test --guards ./internal/loomcli` passed before the commits, on tier 0, which skips the pair-hub test.
`lym gate test --tier 1 --guards ./internal/loomcli` passed after them.

## Self-check

No fork reported a finding: `fix-code-correctness`, `fix-code-consistency` and `fix-proposal` each returned "no findings".

## Disputed

## Deferred

## Handed to the parent

## Rulings
