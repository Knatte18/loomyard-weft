---
dispositions:
  - id: F1
    disposition: fixed
---

# Code round 2 fixer report

## Changes

- F1 (`9ffc05c80`): the doc comment of `holdThrottleSlot` and the throttle section of `docs/gate-farm.md` now state that waiting runs take the slot in lock-try order, not by the farm queue's priority,
  and that other runs' machine choice does not count the runs waiting on the lock.
  Checked against `weighMachines`, which weighs only this machine's pool and the farm's queue report.
- Self-check wording (`f497b374a`): the added doc line now says "a run that chooses between this machine and the farm" in place of "the machine choice".
- Gate failure (`2289661e7`): `lym gate test --guards` over the branch's diff failed in `internal/landingshed` and `internal/testkit/tmuxrec`,
  whose tmux recordings predated the branch's farm status-bar field.
  The recordings are written again from real tmux with `TestRecordings_RealTmux -tmuxrec.write testdata` in tier 2.
  `TestRecordings_Replay` and the `TestPRReview_*` tests failed before and pass after; the final `--guards` run has no failure.

No test was added or had an assertion changed.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency: no findings.
- fix-proposal, LOW, `docs/gate-farm.md` uses "the machine choice" without introducing it: fixed as proposed, in `f497b374a`.

The recordings commit was made after the forks returned, so no lens checked it.

## Disputed

None.

## Deferred

None.

## Rulings

None reached this fixer.
