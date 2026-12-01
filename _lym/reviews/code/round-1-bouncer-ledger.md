---
round: 1
ledger:
  - key: earlier-part-net-still-positive
    rounds: [1]
    status: open
    class: scope
    severity: BLOCKING
    fix: design-wrong
  - key: reconcile-and-fabriccore-tests-unchecked
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
  - key: all-empty-replay-cover-misclaimed
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: given-up-list-incomplete
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
  - key: line-count-table-stale
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: seed-drop-cover-misdescribed
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: removed-assertions-no-loosened-check
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: stale-idempotency-header
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 raised eight findings, none carried from an earlier round.
F1 (BLOCKING) says the cut leaves the earlier part's review-range net at +132, and F2 says the reconcile tests and fabriccore tables the entry names were never checked.
F3 is the one gating-class MEDIUM: the becomes-empty replay case lost its only cover.
F4 to F8 are summary accuracy, a missing `Loosened-Check:` trailer and a stale header line.
