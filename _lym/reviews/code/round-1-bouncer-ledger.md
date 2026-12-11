---
round: 1
ledger:
  - key: hardcap-operator-alone-misses-unread-level
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: override-check-runs-on-write-only
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: beam-without-board-entry-skips-own-overrides
    rounds: [1]
    status: open
    class: decision
    severity: LOW
    fix: design-wrong
  - key: resolvecells-override-before-unread
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: autonomy-page-silent-on-unread-root
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: stale-unread-column-wording
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: slackcli-doc-stale-relay-bound
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 first review: one gating finding (F1, design MEDIUM). F2 is a MEDIUM decision for the parent. F3 to F7 are LOW. No earlier ledger.
