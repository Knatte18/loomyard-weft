---
round: 1
focus:
  - "Batch wait gate: `pastLastReview` compares positions in `GatherRun.Rows` (from `loomrecipe.RowNames`) with a name `loomrecipe.LastReviewRow` picks from expanded rows. For every shipped recipe, including ones with sub-recipe blocks, do the two lists and the status's current producer agree, and is the row picked the one the board entry means by last review row? Check the cases of an empty, unknown or looped-back current row."
  - "Wait record lifecycle: does each write by `Finalize.recordWait` reach the records tree the report reads (`loomengine.LoomDurableDirRel` at the archive tag or branch tip), on every exit from Finalize, including a halt, pause, cancel, crash-resume and the landed path? Does writing a tracked file or its lock mid-Finalize disturb a dirt check or a commit?"
  - "Wait coverage: does every batch wait and parent lock wait Finalize performs get recorded as it ends, including re-acquisition after the lock is freed, and any lock wait outside `parentGuard.ensure`? Are the stretch boundaries and kinds right across holder changes, errors and cancellation, and is the batch kind kept clear of waits that never waited?"
  - "Timing report arithmetic: with landing waits in `runWaits`, check overlap crediting, clipping to the span, sleep subtraction, phase and active-time sums, and landed versus pair-branch reads. Does every consumer of wait kinds (aggregates, rendered output, CLI help, docs) carry the new kinds?"
  - "Finished runs: does a done-state pair run close its span and its publish-finalize phase at its own Friction-Reflect record, with the worktree standing or gone? Does every consumer of run state handle `finished` (medians, buckets, counts, rendering, help and docs), and does `selectPairRuns` change findings for unreadable or non-selected branches in a way the board entry does not license?"
---

Seed focus from the board entry's three asks and a read of the non-test diff.
It does not limit the review to these places.
