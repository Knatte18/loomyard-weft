---
round: 1
ledger:
  - key: realigned-mark-trusted-before-entries-committed
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: over-cap-stuck-lost-after-mark
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: untested-real-entry-recording
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: untested-fill-realign-seams
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: untested-real-hub-recapture
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: untested-fixer-attempts-separation
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: untested-plan-gate-findings-filter
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: realign-range-silent-fallback
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: undecodable-attempt-record-double-way-forward
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: design-wrong
  - key: drift-help-omits-dependency-await
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: untested-run-ahead-align-paths
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: untested-recapture-failure-paths
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: untested-record-realign-error
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: untested-resume-after-capture-halt
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
---

Round 1 opens every key.
Two correctness defects concern state lost between the realigned mark and what follows it on re-entry of Dependency-Await.
The other keys are a silent range fallback, a doubled way forward, stale drift help text and missing test coverage.
