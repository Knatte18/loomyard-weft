---
dispositions:
  - id: F11
    disposition: fixed
---

# Round 2 fixer-report

## Changes

- F11 (fixed as proposed), `_lym/discussion/decision-record.md` D9:
  - The timing is split by step kind. The two release steps set a `ReexecLockWait` of one minute, which equals the deadline of the harness's context (`loop_test.go:182`). The record states why that wait is free: the lock wait polls every 10 ms and returns once the lock frees (`oslock.go:20`, `:57-69`; flock `tryCtx` waits on `time.After` in a `select`).
  - Of the three kept steps, only the rewrite step waits its `ReexecLockWait` out, so it keeps a wait of at most 500 ms over a hold of about 100 ms.
  - Beside the stall sentence, D9 now states the failure side: a rewrite that lands after the wait leaves `Run` to post the notice, so that step's slack is its wait minus its hold.
  - The Rationale names both fresh-start subtests (`loop_test.go:192`, `:481`). It says that the holds and the rewrite sleep are `time.Sleep` calls the `tier0` sleep time counts, and that a lock wait's timer wait in a `select` goes uncounted (`PATTERN-test-speed.md:364-368`).
  - The D9 criterion now reads: no lock wait above 500 ms that its step waits out, and a step that expects the lock to be taken sets a wait of a minute or less.
  - The reviewer left as unverified how long a tier0 run stalls a goroutine. No figure exists, so the record states no slack figure for the release steps and keeps only the rewrite step's slack as its wait minus its hold.
- The twin claim in `_lym/discussion/support-log.md` (Rejected alternatives, the bullet on keeping the real-lock subtests) now counts only the `time.Sleep` holds as sleep time and names the two fresh-start subtests.
- Self-check fixes, in the decision record's D9 and the support log, listed below.

No test was added or changed, so nothing was red-checked. No gate applies to this round's artifact.

## Self-check

- fix-consistency, LOW: D9's heading and its sentence on the refusal waits called every wait short, next to a one-minute release wait. Fixed: the heading now reads "Lock tests wait out only short, test-chosen waits", and the sentence now speaks of the waits the refusals wait out.
- fix-claims, MEDIUM: the support log's "waits of up to three seconds hold each run" is false, because the release waits end at the release. Fixed: the clause is removed.
- fix-claims, LOW: "the bound the loop harness's context sets on `Run`" is false, because `AcquireWriteLockWithin` takes no context. Fixed: the text now says the wait equals the deadline of that context.
- fix-claims, LOW: "Only the rewrite step waits its `ReexecLockWait` out" is false across the whole flow, since the refusal steps also wait it out. Fixed: the sentence now opens "Of these three steps".
- fix-proposal, LOW: once sleep accounting no longer applied, the rewrite step's 500 ms cap had no stated reason. Fixed: D9 now gives the reason, which is that a wait a step waits out adds its whole length to the package's run time. The cap stays as the reviewer proposed.
- fix-way-forward: no findings.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.
