---
round: 1
ledger:
  - key: later-gates-count-untracked-dot-lym
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: other-lym-owned-entries-still-refused
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: design-wrong
  - key: exclude-restore-only-on-success
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
---

Round 1 raised three findings, all open.

- `later-gates-count-untracked-dot-lym` (review F1): the exemption sits only in the check Preflight uses, so the gates reading `verifytree.DirtyPaths` still count an untracked `.lym`. This one gates.
- `other-lym-owned-entries-still-refused` (review F2): `_lym`, `.scratch` and the configured pathspec junctions still refuse with the generic advice when their exclude line is missing.
- `exclude-restore-only-on-success` (review F3): the test helper restores the exclude file only when its asserts pass.
