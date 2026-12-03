# landingshed: pure take, stand, gate-verdict and bisect batch rules

The landing batch's take and bisect steps in `internal/landingshed/finalize_batch.go` mixed their decisions with queue, seam and gate reads.
They had no fast table tests.
This change moves each decision into a function that does no reads, and leaves the reads in the existing methods.
Each new function has a table test.
The take, stand, gate and bisect decisions do not change; the cancel checks in `takeBatch` move, as described below.

## What moved

- `takeBatchEntries` is the take rule.
  It puts the caller's own entry first, then other runs' entries with no outcome that stand, in join order, up to the batch size.
  It asks the `stands` callback of each candidate in turn, stops asking once the batch is full, and returns the callback's error.
  `takeBatch` supplies a callback that does the cancel check, the owner check, building the run's seams and `batchMember.stands`.
- `memberStands` with `standFacts` is the stand rule: a run does not stand when its owner is gone, a pause covers it,
  or its task branch is off the head its entry names.
  A fact not yet read holds its zero value and is never a reason to leave the run out,
  so `batchMember.stands` and `atEntryHead` still stop reading at the first fact that leaves the run out.
- `judgeBatchGate` maps a batch gate's result to `batchGatePassed`, `batchGateUnjudged`, `batchGateBudgetOnly` or `batchGateBlames`.
  `leadBatch` and `bisectBatch` both switch on it instead of repeating the `Unjudged` and `BudgetOnly` checks.
- `chainBisection` holds the longest passing and shortest failing prefix of the chain.
  It offers `next`, `record`, `culprit` and `landable`, and `bisectBatch` drives the loop with them.

## Tests

- `finalize_batch_test.go` gains tier0 table tests for `memberStands`, `takeBatchEntries`, `judgeBatchGate` and `chainBisection`.
  The take rows include one run left out while the others are taken, and a full batch that stops asking.
  The bisection rows pin the prefixes gated for chains of two, four, five and eight commits.
- `finalize_queue_integration_test.go` gains a flow case in `TestFinalizeQueue_LeavesOutAMember`:
  a run whose fixer changes its work at landing is left out while the other two members land.
  That batch remains the one flow test.

## Design decisions

- `takeBatch` checks the cancel error inside the `stands` callback, so only for candidates the take rule asks about,
  and once more after `takeBatchEntries` returns.
  The old loop checked it for every entry, including those skipped by slug, outcome or batch size, and had no check after the loop.
  A cancelled context still returns the cancel error, but the points at which it is noticed differ.
- Seams are built only for a candidate whose owner lives, as before, and kept per slug for the runs taken.

## To check by hand

Nothing outstanding beyond running the new tier0 tests and the loomcli finalize queue flow test.

## Merge danger

**Door:** two-way
**Blast radius:** landingshed
