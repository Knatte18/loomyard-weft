---
round: 2
ledger:
  - key: earlier-part-net-still-positive
    rounds: [1, 2]
    status: open
    class: scope
    severity: MEDIUM
    fix: design-wrong
  - key: reconcile-and-fabriccore-tests-unchecked
    rounds: [1]
    status: resolved
  - key: all-empty-replay-cover-misclaimed
    rounds: [1]
    status: resolved
  - key: given-up-list-incomplete
    rounds: [1]
    status: resolved
  - key: line-count-table-stale
    rounds: [1]
    status: resolved
  - key: seed-drop-cover-misdescribed
    rounds: [1]
    status: resolved
  - key: removed-assertions-no-loosened-check
    rounds: [1, 2]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: stale-idempotency-header
    rounds: [1]
    status: resolved
---

Round 2 carried two of round 1's eight findings.
`earlier-part-net-still-positive` (round 2's F1) fell from BLOCKING to MEDIUM: the net is -115 on the landed commit's figure and +47 on the review-range figure, and the parent rules on which one the entry means.
`removed-assertions-no-loosened-check` (round 2's F2) narrowed to three removed assertions that still need a `Loosened-Check:` trailer.
The other six keys are resolved.
