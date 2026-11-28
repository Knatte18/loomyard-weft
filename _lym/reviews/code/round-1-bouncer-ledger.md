---
round: 1
ledger:
  - key: level-verdict-strings-unpinned
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: table-test-not-tied-to-class-set
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: leaf-pattern-names-readers
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: stopclass-doc-describes-other-packages
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 opened four findings on the new `internal/stopclass` package and its leaf-package PATTERN entry.
Two concern test coverage: unpinned `Level` and `Verdict` strings, and a table test not tied to the table's class set.
Two concern prose: the PATTERN entry naming readers, and the package doc describing other packages.
The review found no mismatch between the settlement table and its answer key.
