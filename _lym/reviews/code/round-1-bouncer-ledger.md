---
round: 1
ledger:
  - key: refremovesdir-extensionless-file-parent-dir
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: missing-root-cause-trailer
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: gatecli-doc-later-named-wording
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 raised three non-gating findings and the loop converged.

- `refremovesdir-extensionless-file-parent-dir` (F1): removing an extensionless file does not account for its parent directory, and the doc of `refRemovesDir` states more than the code does.
- `missing-root-cause-trailer` (F2): no commit of the range carries a `Root-Cause:` trailer for the fixed defect.
- `gatecli-doc-later-named-wording` (F3): the gatecli doc says "later named" where the code compares card numbers.
