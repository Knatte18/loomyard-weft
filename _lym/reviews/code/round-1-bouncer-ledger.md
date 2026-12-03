---
round: 1
ledger:
  - key: file-length-closed-list-bound-unstated
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 raised one finding (F1).
The file-length background says no file joins the ratchet list,
but the guard cannot tell a new entry from an original one, and no `Bound:` line says so.
The review's fix text gives the exact line to add.
