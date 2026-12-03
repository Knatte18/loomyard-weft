---
round: 2
ledger:
  - key: runs-hub-registrations-not-package-level
    rounds: [1]
    status: resolved
    class: design
    severity: BLOCKING
    fix: mechanical
  - key: chain-tip-member-landing-and-row-unasserted
    rounds: [1]
    status: resolved
    class: scope
    severity: MEDIUM
    fix: mechanical
  - key: pure-core-move-deferred-without-ruling
    rounds: [1, 2]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: summary-opening-overclaims-coverage
    rounds: [1]
    status: resolved
    class: consistency
    severity: LOW
    fix: mechanical
---
Round 1 raised a BLOCKING finding on lazily built hub registrations, a missing tip-member assertion,
a deferred pure-core move and an overclaiming summary opening.
Round 2 found all of these resolved except the pure-core move.
That move stays open, now classed `design`: the review says the parent ruled it in scope.
Its fix splits `judgeMember` into a read step and a pure decision with a tier 0 table, which is new structure needing a fresh review.
