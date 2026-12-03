---
round: 1
ledger:
  - key: intake-filter-test-handwrites-hubissues-reads
    rounds: [1]
    status: open
    class: decision
    severity: BLOCKING
    fix: design-wrong
  - key: dobbyengine-intake-seams-not-moved-to-real-wiring
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: intake-test-comment-overclaims-handle-check
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: inventory-list-closure-row-verdict-omits-board-half
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: summary-claims-unrecorded-issues-listing-unchanged
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 opens the ledger.
The two heavier items each set the decision record's ask against what the diff can or did do, and each needs the parent's ruling:
the filter test feeds hand-written `hubissues` reads, which `PATTERN-test-stand-ins` forbids,
and the `dobbyengine` intake tests keep their hand-written closures.
The rest are local wording corrections in a test comment, an inventory row and the change description.
