---
dispositions:
  - id: F14
    disposition: fixed
---

## Changes

All edits are in `_lym/plan/07-farm-server-policy.md`.

- F14: added `internal/farmserve#TestAnUpdateThatArrivesBrokenIsGivenUp` and `internal/farmserve#leasedSession.checkCleanedUp` to the Edit list.
  The Queue report paragraph now states that `scheduler.report` with an empty peer returns the whole farm unfiltered, `Hold` included.
  It names the four existing callers that pass an empty peer and keep their assertions unchanged.
  The premise held: `grep "\.report()"` finds the callers the review lists, and both new targets are in `package farmserve`.
- Self-check follow-up: the Tests paragraph now says `answerLog.askAs` names the scheduler caller `<share's peer name>/hub`, so the `<peer>/` filter matches the runs the new `TestScheduler` row holds.

No test was added or changed in code, so no red-check applies.

## Self-check

- fix-consistency: no findings.
- fix-claims: no findings.
- fix-proposal: MEDIUM, `askAs` caller key unspecified, so the new row's non-empty-peer filter could hide peer A's own holders: fixed as proposed.
- fix-proposal: LOW, empty-peer rule silent on `Hold`: fixed as proposed.
- fix-affected-set: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
