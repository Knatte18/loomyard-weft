---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
---

## Changes

- **F1** (`cce8a100c`, `af031b32c`): a passing probe now passes a bisection prefix only when the probe checks every failure of the chain gate's first run.
  - A new `onRerun` hook on `verifyGate` gets what the first run failed before the rerun of its failed tests.
    The hook did not exist, which the review's `fix` named as unverified.
  - `gateChainCommit` returns that to `bisectBatch`, and `failedTestsProbe` sets `coversGate` from it.
  - A chain gate that also had budget findings keeps each prefix's whole gate (from the self-check).
  - The comments in `doc.go`, `bisectBatch`, `gateChainCommit` and `failedTestsProbe` state the new rule.
  - The change description at `_lym/landing/summary.md` states it too, and `lym loom validate-description` passes.
- **F2** (`2506505e3`): the Bisection bullet of `pattern/PATTERN-landing.md` states the rule the code holds.

Red checks, each on tier0 with the break restored afterwards:

- `TestGateChainCommit_ProbeDecidesWhetherTheWholeGateRuns/PartialProbePasses`: with `coversGate` ignored in `gateChainCommit`, the whole gate did not run.
- `TestGateChainCommit_ProbeDecidesWhetherTheWholeGateRuns/FailureRerunInTwoTiers`: with the hook handed an empty list, the returned first failures were empty.
  The row's budget-findings input and `overBudget` expectation were added after this check and were not broken on their own.
- `TestFailedTestsProbe_RunsOnlyNamedGoTests/GateFailedInAnotherTierToo`: with `coversGate` always true, the probe read as covering.
- `TestFailedTestsProbe_RunsOnlyNamedGoTests/GateWasOverBudgetToo`: with `overBudget` ignored, the probe read as covering.
- `TestLeadBatch_RunsTheWholeGateOnAPrefixWhenTheProbeHoldsOnlyPartOfTheChainsFailures`: with `leadBatch` dropping the chain's failed tests, the test panicked on its nil queue once the bisection blamed a run.

## Self-check

- fix-code-correctness, LOW, no test covered the handoff from `leadBatch` to the probe: fixed, with the `TestLeadBatch_...` test above.
- fix-code-consistency, LOW, the change description named one of the ways a probe holds only part of the failures: fixed.
- fix-proposal, MEDIUM, a chain gate with budget findings counted as covered: fixed.
- fix-proposal, LOW, the same change-description sentence: fixed, merged with the consistency finding.

## Disputed

None.

## Deferred

None.

## Rulings

None.
