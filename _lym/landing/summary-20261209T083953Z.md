# Timing report: implementer phase apart from review, waiting batches

`lym report timing` misread the implementer phase of tapestry and jacquard runs in two ways.
Its `webster` phase also counted the code review rows, the drift checks around them and the `Describe` row,
so the reported phase ran well above the implementer row itself.
A batch the implementer recorded `waiting` on the run's parent, such as one held up on a step only the operator can take, counted as active time.

## What changes

- **Phases.** In the tapestry and jacquard phase tables, the `Code` row family, `Drift-Verify` and `Drift-Recheck` now count under `review`,
  and `Describe` under a new `describe` phase.
  The `webster` phase now holds the implementer row alone, `Weave` or the earlier `Webster`.
  The darn and hardener tables are unchanged.
- **Waits.** A new wait kind, `batch_waiting`, counts the time a batch stood recorded waiting on the run's parent.
  `readBatchWaits` walks the first-parent history, at the run's tip and from the span's opening, of the webster and weaver state files.
  A batch waits from the commit whose state copy records it waiting to the first later commit whose copy does not.
  One still waiting at the last such commit waits to the span's close.
  Like every other wait, it is netted against sleep and overlapping waits and taken out of the run's active seconds.
  It shows in the per-run and per-bucket tables.
  A state copy that does not decode is a finding and is passed over.
- **Supporting reads.** `runplan.ParseStateCopy` decodes the run-plan part of a committed state file,
  and `(*runplan.BatchState).WaitsOnParent` reports a batch waiting on the parent.
  Webster's own check now calls the latter.
  `websterengine.StateRel` names webster's state file the way `weaverengine.StateRel` already names weaver's.

## Design decisions

- `Describe` gets its own phase rather than joining `review`, so the change description's time reads apart from the review's.
- The drift checks count under `review`, as they already do in a darn run.
- A waiting batch's time stays in the `webster` phase, as every other wait's time stays in its row's phase.
  The wait is reported beside the phases and comes out of active time.
- The wait's end is the commit whose state copy no longer records the batch waiting.
  The state file keeps only each batch's latest record, so its history is the one place the wait's start and end both survive.
- Each run adds two path-filtered history walks from its own tip, bounded by its span's opening.
  `TestComputeTiming_WalksTheRecordsBranchOnce` still pins one walk of the records branch itself, and now leaves these per-run walks out of its count.

## Tests

- `TestComputeTiming`'s phase rows and expected totals move the review, drift and `Describe` rows out of `webster`.
- A new row covers `batch_waiting`:
  a webster batch that waits and resumes, a weaver batch still waiting at the span's close,
  a state copy that does not decode, and a copy committed before the run's opening that enters no wait.

## Merge danger

**Door:** two-way
**Blast radius:** `reportengine`
