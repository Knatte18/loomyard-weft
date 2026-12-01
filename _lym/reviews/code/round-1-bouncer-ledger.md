---
round: 1
ledger:
  - key: push-recorder-helper-stale-name
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 raised one finding (F1): the push-recorder helper and its re-export still carry the name of the old seam swap.
Its fix is a rename the finding text spells out in full, so it is mechanical.
