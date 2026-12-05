---
round: 1
ledger:
  - key: suffix-match-tier-dir-relative
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: lexer-bom-and-lone-cr
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: pytest-plugins-string-comma-split
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: farm-listen-empty-language-probe
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: dotnet-only-comment-wording
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: blast-radius-too-narrow
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 raised F1 to F6, mapped to the keys above in order.
F1 gates (design, MEDIUM); the rest are LOW.
Every fix text names the exact edit, so all are marked mechanical.
