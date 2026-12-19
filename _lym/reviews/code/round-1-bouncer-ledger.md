---
round: 1
ledger:
  - key: verdict-list-mapping-item-unjoined
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: doc-repeats-list-separator-literal
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 raised two findings.
The reader that joins a verdict's list values covers only lists of scalars, so a list item that YAML reads as a mapping (and likewise an alias or nested list) still fails the parse.
The package doc also repeats the separator literal that a constant holds.
