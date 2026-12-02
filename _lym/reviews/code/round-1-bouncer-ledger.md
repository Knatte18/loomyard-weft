---
round: 1
ledger:
  - key: push-rejection-classes-uncovered
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
  - key: pattern-background-cites-deleted-tests
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: counting-run-unmarked-git
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: summary-says-tests-not-run
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: tautological-owner-tag-name
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: fatalf-off-test-goroutine
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: production-comments-name-deleted-test-uses
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: hubforge-comments-name-live-state-harness
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 raised eight findings, all open.
F3 (`counting-run-unmarked-git`) is the one gating finding.
Every fix is a local correction its finding text already spells out.
