---
verdict: APPROVED
prior:
  - id: F1
    status: resolved
    answer: "readBatchWaits now decodes a Weaver copy through weaverengine.ParseState, and waitEnd closes the wait at the earliest attempt of a waiting batch begun after the wait opened. Weaver commits its run directory only through commitRecords (endAttempt, recordDoneWithoutSpawn) and the run-record commit after the plan-level verify. The re-entry save at run.go:449-453 is not committed, so the next commit after a waiting copy carries the resumed attempt's beganAt. The rewoven row of TestComputeTiming asserts the literal 600 s."
  - id: F2
    status: resolved
    answer: The blast radius reads dobby, and What changes names the row-overrun stall bound.
  - id: F3
    status: resolved
    answer: "Accepted as fixed differently: both implementers' histories are walked when the tip holds either state file, which covers a rework followed by the other implementer and keeps darn and hardener runs from walking. The rewoven row covers a tag that holds only Webster's file."
  - id: F4
    status: resolved
    answer: websterStateRel is gone, and active.go names Webster's file through websterengine.StateRel.
  - id: F5
    status: resolved
    answer: PhaseReview's comment names the Code review or Harden rows and the Drift rows.
---

No new finding.
The round's changed hunks resolve every prior finding, and `lym gate test` over `internal/reportengine`, `internal/runplan`, `internal/weaverengine` and `internal/websterengine` passed at tier0.

## Focus verdicts

- **Batch-wait open and close.**
  A wait opens at a commit of either state file whose copy holds a non-terminal batch with status `waiting`, and closes at the file's next commit.
  For Weaver, it closes earlier at the resumed attempt's `beganAt` when the next copy records one.
  Weaver clears the waiting status and saves the attempt at run.go:449-453 without committing.
  Its commits come only from `endAttempt`, `recordDoneWithoutSpawn` and the run record after the plan-level verify, so no implementer time between resume and attempt end counts as waiting once that attempt's end is committed.
  An attempt still running with no commit counts as waiting, as doc.go and the summary say.
  Webster commits `_lym` when begin-batch or recover-batch spawns, so closing its wait at the next commit loses no waiting time and counts no active time.
- **History walk after a rework.**
  `holdsImplementerState` gates the walk on either file at the tip, and the walk then reads both files' histories.
  A commit that removed the file closes an open wait.
  `Since` from the seed stamp bounds the walk to the run: the rewoven row's walk passes over the earlier run's ws commits on the same chain.
  A tip holding neither file walks nothing; that is the trade-off F3's disposition accepted.
- **Decoding through the owner's parser.**
  Weaver's copies decode through `weaverengine.ParseState`, and Webster's through `runplan.ParseState`, which decodes the run-plan part `runplan` owns.
  reportengine declares no JSON key of either file.
- **Webster's state path.**
  `websterengine.StateRel` is the one derivation; active.go no longer builds it.
- **Change description.**
  Its claims match the diff.
  Phases still sum to the span with sleep, and waits come out of active seconds only.
  So dobby's medians move with the phase split, not with the new wait, as the summary says.
  `dobby` is a defensible single word for the blast radius:
  the report's own figures are the direct effect, and dobby's stall bound is the effect that acts on runs.
  `two-way` holds: the medians record keeps its format, and dobby recomputes it within its maximum age.
- **Phase comments.**
  PhaseWebster, PhaseReview and PhaseDescribe agree with the tapestry, jacquard, darn and hardener tables.
  The darn and hardener Describe rows stay under write.
  PhaseWrite's comment names only the darn run, though the hardener's Describe row counts there too.
  That comment is outside this round's changed hunks and below BLOCKING, so it is noted here and not raised.
