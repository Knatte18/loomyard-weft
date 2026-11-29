---
round: 2
ledger:
  - key: bolt-hold-with-reason-names-refused-resume
    rounds: [1]
    status: resolved
  - key: hold-refusal-untested
    rounds: [1]
    status: resolved
  - key: hold-lifted-between-ticks-not-marked
    rounds: [1]
    status: resolved
  - key: every-covered-stop-counts-as-hand-back
    rounds: [1, 2]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: orch-role-says-dobby-never-resumes-paused-run
    rounds: [1]
    status: resolved
  - key: dobbyruns-pause-fields-untested
    rounds: [1]
    status: resolved
  - key: lift-resume-not-parked-path-undriven
    rounds: [1]
    status: resolved
  - key: blast-radius-understated
    rounds: [1]
    status: resolved
  - key: bolt-hold-lift-texts-and-overview-stale
    rounds: [1]
    status: resolved
  - key: machine-move-can-lose-hold
    rounds: [1]
    status: resolved
  - key: lift-refusals-and-done-drop-untested
    rounds: [1]
    status: resolved
  - key: hold-flag-wiring-untested
    rounds: [1]
    status: resolved
  - key: stop-in-pause-second-missed
    rounds: [1]
    status: resolved
  - key: entryless-stop-before-first-tick-not-resumed
    rounds: [1, 2]
    status: open
    class: decision
    severity: LOW
    fix: design-wrong
  - key: report-holds-lists-unchanged-slug
    rounds: [1]
    status: resolved
---

Round 1 raised findings in three areas: holds, the choice of which stops the lift resumes, and coverage and prose.
Round 2's review marks all of them resolved except the two `decision` keys on which stops count as a pause's hand-back:

- `every-covered-stop-counts-as-hand-back`: any stop under a covering pause is resumed at the lift, whatever its cause.
- `entryless-stop-before-first-tick-not-resumed`: a stop that appends no history entry before the dobby's first tick is never resumed.

Each waits for a ruling from the run's parent.
