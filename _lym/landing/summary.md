# landingshed: landing batch take and bisect rules as pure functions

The landing batch's take and bisect steps in `internal/landingshed/finalize_batch.go` mixed their decisions with queue, seam and gate reads.
They had no fast table tests.
This change moves each decision into a function that does no reads, and leaves the reads in the existing methods.
It covers each new function with a table test.
Landing behaviour does not change.

## What moved

- `takeBatchEntries` is the take rule.
  It puts the caller's own entry first, then other runs' entries with no outcome that stand, in join order, up to the batch size.
  It stops asking whether a run stands once the batch is full.
  `takeBatch` now passes it a callback that does the reads: cancellation, owner liveness, building the member's seams and `stands`.
- `memberStands` decides from `standFacts` whether a queued run still stands.
  A run does not stand when its owner is gone, a pause covers it or its task branch is off its entry's head.
  `batchMember.stands` and `atEntryHead` read the facts in the same order as before, stop at the first one that leaves the run out, and ask `memberStands`.
- `judgeBatchGate` maps a batch gate's result and reason to a verdict: passed, unjudged, budget-only or blames a run.
  Both `leadBatch` and `bisectBatch` switch on it, so the two share one order of checks.
- `chainBisection` holds the bisection's state: the longest passing prefix and the shortest failing one.
  `next` names the prefix to gate, `record` takes the verdict, and `culprit` and `landable` give the result.
  `bisectBatch` keeps the gate runs, the outcome writes and the landing.

## Tests

`finalize_batch_test.go` gains one tier0 table test per rule, beside the existing `memberMayLand` test:

- `TestMemberStands_LeavesOutEveryCause`: each cause, and a run with nothing read yet.
- `TestTakeBatchEntries_TakesStandingRunsInJoinOrder`: join order with the own entry first, entries with an outcome skipped, the size cap, no `stands` call once the batch is full, and a returned error.
  It also covers a batch in which one run does not stand and the runs after it are still taken.
  No existing test covered that case.
- `TestJudgeBatchGate_VerdictPerResult`: each verdict.
  An unjudged result wins over budget findings, and budget findings beside other failures blame a run.
- `TestChainBisection_FindsFirstFailingCommit`: the prefixes gated, the culprit and the landable prefix for chains of two to eight commits.

## Design decisions

- The take rule gets its "stands" answer from a callback instead of a precomputed list of facts.
  The rule must stop asking once the batch is full, so no reads are made for runs it will not take.
- `standFacts` marks the head as read with its own flag instead of treating an empty head as unread.
  This keeps the old comparison exact: an empty head read from a branch still leaves the run out.
- The loomcli landing-queue integration test stays the one flow test of a batch.

## Merge danger

**Door:** two-way
**Blast radius:** landingshed
