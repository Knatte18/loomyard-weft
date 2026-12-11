---
verdict: APPROVED
findings:
  - id: F1
    carries: F2
    severity: LOW
    class: decision
    location: internal/reportengine/timingspans.go:51
    summary: The goal asks to drop the row from reportengine's timing-span maps, and the diff keeps the name Friction-Reflect there as legacyFrictionReflectRow. The decision record's ruling arbiter-r1-63a846 keeps that mapping, but no added entry is listed this round, so the held finding cannot be resolved here.
    fix: Leave the code in place and defer this finding to the run's parent. The record's ruling arbiter-r1-63a846 already keeps the legacyFrictionReflectRow mapping in loomPhases, darnPhases and hardenerPhases, so the parent can close it on that ruling. The other choice is to order the strict drop from those three maps, with the matching legacyFrictionReflectRow rows in timing_test.go.
  - id: F2
    carries: F3
    severity: LOW
    class: decision
    location: contracts/recipes/arras-recipe.yaml:98
    summary: The goal makes the drop conditional on no hub holding a run whose status names Friction-Reflect, or Finalize with it next. The change description reports that check for the owner machine's hubs only. The decision record's ruling arbiter-r1-eb1012 accepts that partial check, but no added entry is listed this round, so the held finding cannot be resolved here.
    fix: Leave the code in place and defer this finding to the run's parent. The record's ruling arbiter-r1-eb1012 already accepts the partial precondition check, so the parent can close it on that ruling. The other choice is to confirm, before landing, that no hub on another machine holds a status naming Friction-Reflect.
prior:
  - id: F1
    status: resolved
    answer: skipsCheck's currentProducer seam now returns the state with the producer, and the skip is producer == loomshed.NameFinalize && runState != shedengine.StateDone (prepush.go:252). prePushCheckOf's closure returns status.CurrentProducer and status.State. TestSkipsCheck has AtFinalize (running, want true) and DoneAtFinalize (done, want false), and both pass under lym gate test.
  - id: F2
    status: open
    answer: Held by the parent. The record's ruling arbiter-r1-63a846 settles it, but this round lists no added entry whose title the answer could quote, so it is carried as F1.
  - id: F3
    status: open
    answer: Held by the parent. The record's ruling arbiter-r1-eb1012 settles it, but this round lists no added entry whose title the answer could quote, so it is carried as F2.
  - id: F4
    status: resolved
    answer: timing_test.go now names the row through legacyFrictionReflectRow in the failure message, with the argument order the fix asked for.
---

### [LOW] The timing-span maps keep the legacy Friction-Reflect name (carried, held by the parent)

**Location:** internal/reportengine/timingspans.go:51

**Issue:** This is carried from round 1, unchanged.
The decision record's `## Rulings` section holds arbiter-r1-63a846, which keeps this mapping.
Under the rubric, a ruling settles a finding, so it should not be raised again.
The prior-findings rules let a held finding be resolved only by quoting the title of a listed added entry, and this round lists none.
Those two rules conflict, so the finding is carried at a lower severity, and the fix points the parent at the ruling that closes it.
The code matches the ruling: the string is a report-local constant, and no loom constant or recipe row names it.

### [LOW] The precondition check covered only the owner machine (carried, held by the parent)

**Location:** contracts/recipes/arras-recipe.yaml:98

**Issue:** This is carried from round 1, unchanged.
The record's ruling arbiter-r1-eb1012 accepts the partial check.
It is carried for the same reason as the finding above: this round lists no added entry, so the held finding cannot be resolved.

## Focus question settled

The focus asked whether the pre-push owner and ended-entry check still runs for a finished run, and whether the `Finalize` skip applies only while `Finalize` has not finished.

- `skipsCheck` (prepush.go:237-253) returns true for `Finalize` only when the state is not `shedengine.StateDone`.
  For a finished run, the status reads `Finalize`/done, because `shedengine` persists `StateDone` under the terminal row's name (run.go:486).
  `skipsCheck` returns false for it, so `guard` runs the reconcile and the owner and ended-entry verdicts.
  This matches the behaviour before the diff, when a finished run stood at `Friction-Reflect`/done and the skip did not apply.
- A run still inside `Finalize` (running, paused, blocked, failed) keeps the skip, as before the diff.
- A legacy status at `Friction-Reflect` names a producer other than `Finalize`, so the check runs, as before.
- `prePushCheckOf`'s closure passes `status.State` from the same `state.ReadJSON` read, and the zero status of a missing file gives an empty producer, so the check runs (the `NoStatusFile` row).
- The `TestSkipsCheck` table (prepush_test.go:458-462) covers both `Finalize` states: `AtFinalize` (`StateRunning`, want true) and `DoneAtFinalize` (`StateDone`, want false).
  `lym gate test ./internal/loomcli -- -run 'TestSkipsCheck|TestNewCommitStatusSeam_BoardStatus'` passed 12 of 12.

I also checked every other production site that compares the current producer with `Finalize`, looking for a regression from a done run now standing at `Finalize`, and found none:

- `battenshed`'s `FinalizePastMerge` holds the lock only for running or transient-failed states.
- `looplock.go:202` and `battencli/parentlock.go:72` require `StateRunning`, and `circling.go:200` requires `StateBlocked`.
- `wiring.go:341` handles the done state in its own branch first.
- `pairteardown/runread.go:292` ORs with the done state.
- `fabriccore`'s `FinalizeEnteredByPair` finds `Finalize` in the history first.
- `pawlengine` keys on pawl's own status, and no pawl recipe held the row.

## Rejected

- `prePushCheck.skip`'s field doc at prepush.go:51 still says "the run stands at Finalize", where the skip now covers only a `Finalize` that has not finished.
  This is a stale comment outside the changed hunks, and not BLOCKING, so this incremental round raises no finding on it.
- `skipsCheck`'s doc says "while Finalize runs", but the code also skips a paused or blocked `Finalize`.
  "Not yet finished" would be more exact.
  This is wording only and not BLOCKING, so no finding is raised in this incremental round.
