---
round: 1
ledger:
  - key: guard-test-runs-twice-in-edited-share
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: test-file-edit-selects-by-file-tier-not-package
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: design-wrong
  - key: vet-does-not-count-assertion-removed
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: plan-spec-and-test-speed-describe-old-card-gate
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: covered-package-pass-transitive
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: edited-tier-selection-widens-past-tier1
    rounds: [1]
    status: open
    class: decision
    severity: LOW
    fix: design-wrong
---

Round 1 raised six findings: F1 to F6, mapped in that order to the keys above.
F1 and F3 are gating (`design`, MEDIUM).
F2 asks that edited test files select by package rather than by each file's own tier.
F4 is a stale spec and pattern description of the card gate.
F5 is a non-transitive covers edge case.
F6 is a parent decision on whether the edited-tier closure should stay wider than tier1.
