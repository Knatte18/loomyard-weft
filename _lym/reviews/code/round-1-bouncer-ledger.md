---
round: 1
ledger:
  - key: default-owned-copy-untested
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: masksize-comment-stale
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: owned-copy-skips-unlogged
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
---

Round 1 (first round, no prior ledger).
F1 maps to `default-owned-copy-untested`, F2 to `masksize-comment-stale`, F3 to `owned-copy-skips-unlogged`.
Each fix text names the exact edit, so all three are mechanical.
