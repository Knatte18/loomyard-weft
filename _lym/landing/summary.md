# A lock holder whose fixer change passed its pre-verify leads a batch

Two runs at Finalize on one parent verified one after the other instead of as one batch.
The run that took the parent lock had a Finalize entry holding a fixer change:
its pre-verify had failed, its fixer had fixed the failure, and a second pre-verify had passed the fixed head.
Another landing then moved the parent during its lock wait, so that pass no longer stood.
A run holding a fixer change never led a batch, so the holder merged and verified alone under the lock,
and the run queued behind it waited for a verify of its own afterwards.
The waiter had not jumped the queue: the holder had joined the lock queue first, at the front, on its return from the fixer.

## What changes

- `landingshed.Finalize` now lets a lock holder lead a batch when its entry holds a fixer change that this pass's pre-verify passed at the current task head.
  That pre-verify judged the change, so the run takes the queued runs like any leader.
  Its own `failed` queue outcome, set before its fixer ran, is cleared when it leads.
  The decision moves out of `landUnderLock` into `leadsBatch` in `finalize_batch.go`.
- A failing batch with such a leader is bisected with the leader as first suspect:
  the prefix holding the leader's own commit alone is verified first,
  so a bad fixer change is blamed in one run and the bisection only halves the rest when it passes.
- A fixer change that no pre-verify passed at the current head still leads no batch and lands in none.
  That includes a run whose Finalize resumed in a new process, since the pre-verify's pass is kept in the process alone.

`pattern/PATTERN-landing.md` and the `landingshed` package doc state the new rule.
`finalize.go` shrinks by five lines, and its file-length ratchet entry is lowered to match.

## Design decisions

- "Judged by a gate pass" reads this pass's pre-verify result at the current task head, not the fixer attempt record's `Judged` field.
  `Judged` is also set when the fixer's own turn reports the change fixed,
  and moved forward when a parent merge lands on it, neither of which is a landing verify of that head.
- The leader-first order applies only to a leader holding a fixer change; every other bisection halves as before.

## Tests

- `TestFinalizeQueue_LandsABatch` gains `ALeaderWhoseFixerChangePassedItsPreVerifyLandsAWaiterInOneBatchGate`.
  It replays the incident over a real hub:
  the leader holds a fixer change and a `failed` entry, another run holds the lock during its pre-verify,
  and that run's landing moves the parent before releasing.
  The test expects the pre-verify on the branch, then a single verify over the batch's chain commit, with both runs landed.
  Before this change the leader verified alone on its branch and the waiter stayed unlanded.
- `TestChainBisection_FindsFirstFailingCommit` gains rows for a suspect leader that fails, and one that passes with a later commit failing.

## Merge danger

**Door:** two-way
**Blast radius:** landing
