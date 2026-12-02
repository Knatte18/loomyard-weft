---
round: 1
ledger:
  - key: hand-pin-vs-stored-row
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: d7-status-line-activity-unpinned
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: d8-admission-unbounded-thin-rate
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: d10-reservation-missing-fields
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: d10-admission-not-one-lock-hold
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: d10-reservation-lapse-gap
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: d8-unweighted-rate-mean
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: d6-upgrade-starts-unread
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: d9-default-run-resume-vs-d1
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: d7-pre-change-sessions-uncounted
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: d13-bound-misstates-effects
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: d13-relaunch-ends-its-caller
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: d1-rename-step-misses-entry-account
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: d8-seven-day-criterion-pins-nothing
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: t7-config-version-skew-parent-call
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: mechanical
  - key: d9-moving-resumes-miscounted
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: d1-legacy-number-above-26
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: design-wrong
  - key: d2-seed-skips-register-refusal
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: d2-registry-place-in-hubs-dir
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: d8-rate-span-no-upper-bound
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: seam-constraint-omits-machine-start-beamup
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: d7-account-form-and-no-hub-call
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: d1-unset-tool-fact-uncited
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: question-ledger-drift
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: review-criteria-miss-doc-statements
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: support-log-note-among-rejected
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1, first ledger: 26 findings, all open, none relabeled.
Gating blockers are the hand-pin marker (F1), the status line activity fact (F2) and thin-rate admission (F3).
The admission, reservation and rate findings (F4, F5, F6, F7) cluster in D8 and D10.
F15 (T7 skew) is a `decision` for the run's parent, not the fixer.
