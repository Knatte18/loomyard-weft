---
round: 1
ledger:
  - key: python-canonical-handle-check-cannot-fail
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: python-package-self-glyph-gap-unpinned
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
  - key: change-description-defect-miscount
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 raised three findings on the Python glyph chain test and its change description.
The canonical-handle check passes without any canonicalization on rows whose draft equals the expected text, and its substring match is unanchored.
The scope-guard table pins no one-segment module or package self glyph.
The change description states a defect count that its own list does not bear out.
