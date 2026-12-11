---
round: 1
ledger:
  - key: runner-never-records-gate-verdict
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: ungated-start-relaunch-loom-recipe-check
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: guard-widenings-no-loosened-check-trailer
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: mechanical
  - key: unreadable-result-fails-every-verb
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: spawnrunner-run-root-after-start
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: one-broken-strand-fails-list
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: displayanchor-not-checked
    rounds: [1]
    status: open
    class: scope
    severity: LOW
    fix: mechanical
  - key: pattern-departure-trailers-unneeded
    rounds: [1]
    status: open
    class: decision
    severity: LOW
    fix: mechanical
  - key: strandbroker-doc-overclaims-purity
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: runandsync-duplicates-run-verb
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 (F1 to F10, in the order of the ledger keys above). Two gating design findings at MEDIUM: the gate verdict has no writer, and plain start and relaunch go through the loom recipe check. The MEDIUM decision about guard widenings without a Loosened-Check trailer is for the parent. The other seven findings are LOW.
