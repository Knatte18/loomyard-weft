---
round: 1
ledger:
  - key: bolt-hold-with-reason-names-refused-resume
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: mechanical
  - key: hold-refusal-untested
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: mechanical
  - key: hold-lifted-between-ticks-not-marked
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: every-covered-stop-counts-as-hand-back
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: orch-role-says-dobby-never-resumes-paused-run
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: dobbyruns-pause-fields-untested
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: lift-resume-not-parked-path-undriven
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: blast-radius-understated
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: bolt-hold-lift-texts-and-overview-stale
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: machine-move-can-lose-hold
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: design-wrong
  - key: lift-refusals-and-done-drop-untested
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: hold-flag-wiring-untested
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: stop-in-pause-second-missed
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: entryless-stop-before-first-tick-not-resumed
    rounds: [1]
    status: open
    class: decision
    severity: LOW
    fix: design-wrong
  - key: report-holds-lists-unchanged-slug
    rounds: [1]
    status: open
    class: design
    severity: NIT
    fix: mechanical
---

Round 1 is the first round, so every key is new and open.

The findings cluster in three areas:

- Holds: what a hold reason does to refusals, to the adopt's bolt-hold entries and to the dobby's lift resume.
- The lift resume: which stops it treats as the pause's hand-back.
- Coverage and prose: untested new behaviour, and role, help and summary text that lags the change.

The two `decision` keys each leave a choice to the run's parent.
