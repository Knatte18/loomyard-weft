---
round: 1
ledger:
  - key: replaced-binary-restart-removal-out-of-scope
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: tent-git-writes-background-stale-retry
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: missing-layer-refusal-constructor-only-test
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: missing-layer-way-forward-retry-advice
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 raised four findings on the tenter v0.11.0 bump.
The diff also removes the replaced-binary restart, which the record's bump-only scope does not cover; that waits for the parent's ruling (F1).
The others follow from the removal or the bump: a stale background sentence (F2), a constructor-only test (F3) and retry advice in a refusal message (F4).
