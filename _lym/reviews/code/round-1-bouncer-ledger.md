---
round: 1
ledger:
  - key: setup-ramroot-remount-dead
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: mechanical
  - key: setup-pkill-misses-previous-server
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: stale-farm-installs-packages-wording
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: store-masks-untested-at-run-level
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: summary-door-two-way-should-be-one-way
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: probe-not-root-guard-untested
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: setup-dpkg-config-files-counted-installed
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: core-limit-production-server-passes-true
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: loosened-check-trailer-misses-removed-assertion
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 is the first round, so no earlier ledger exists.
The review raised nine findings, F1 to F9, in the order above.
F1 is the only BLOCKING finding: setup step 4 chowns the RAM root before its ownership check, so the remount never runs.
F2 and F4 are the other gating `design` findings at MEDIUM.
