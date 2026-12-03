---
round: 1
ledger:
  - key: merge-without-removal-names-upserted-entry
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: gone-handle-heads-no-slug-group
    rounds: [1]
    status: open
    class: scope
    severity: LOW
    fix: mechanical
  - key: merged-slug-with-space-read-back-truncated
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
---

Round 1 raised three findings, none seen before.
F1 (MEDIUM, design) makes a merge that removed nothing name the upserted entry, so a `set_status` change on another entry lands in the wrong digest group.
F2 (LOW, scope) lets a gone handle head the no-slug group.
F3 (LOW, design) reads a note slug holding a space back truncated.
Each fix is a local correction that its finding text already specifies.
