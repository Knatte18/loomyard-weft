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
---

# Round 1 fixer-report

## Changes

- **F1** (commit `ff82881a0`): the stencil's darn package cut now counts only packages the part edits by hand, never packages a tool only moves files into or out of.
  The three-part bullet now says chained parts the size cut forces count toward the bound, and that a split past three states in `parts_reason` that its parts are cut by size.
  Self-check follow-up (commit `c8cfd273e`): "chained darns" widened to "chained parts", so it also covers arras parts cut at 4,000 lines.
  The spec's `parts_reason` key names the size-cut reason.
- **F2** (commit `ff82881a0`): `costLines` judges only the first `runCountPattern` match, through `FindStringSubmatch`.
  The refusal detail asks for the run count first.
  The spec's `line` key says the run count is the first `<N> runs`, and its `cost-runs` entry says the same.
  The stencil's `cost.line` bullet says to state the run count first.
  New `TestCheck` row `ProposalCostLineMisstatesTheRunCountBeforeACellsSampleCount` (`5 runs; the cell rests on 2 runs` for two parts, wants `cost-runs`).
  Red-checked: with the old any-match rule restored, the row failed with `Check() findings = []; want [cost-runs]`; the rule was then restored and the gate passed.
- **F3** (commit `154fc54ab`): the orch's split approval now weighs the run count and per-run cost that the cost line states, and checks whether a split past three parts gives a `parts_reason` for each part past the third, naming a merge where it does not.
- **F4** (commit `ff82881a0`): the parts-over-bound detail now reads `why each part past the bound of %d cannot merge into another`.
- The change description `_lym/landing/summary.md` is updated for F1 to F3 and the new test row; `lym loom validate-description` passes.

Gate: `lym gate test` passes over `./internal/raddleparser ./contracts/stencils ./contracts/orchrole ./internal/loomshed ./internal/loomcli`.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency, LOW, change description stale against F2 and F3: fixed (summary updated, validator passes).
- fix-consistency, LOW, spec `parts_reason` does not mention the size-cut reason: fixed (sentence added to the spec's `parts_reason` key).
- fix-proposal, LOW, the bound sentence covers only chained darns and not arras parts cut by size: fixed ("chained darns" changed to "chained parts").
- fix-affected-set: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
