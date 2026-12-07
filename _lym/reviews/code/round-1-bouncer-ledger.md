---
round: 1
ledger:
  - key: alphabet-scan-misses-import-forms
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: batch-doc-names-csharp-resign
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: blast-radius-understated
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 raised only LOW findings, each a local correction that its own fix text settles:
the alphabet scan's handling of dot and repeated imports, the C# wording in `Batch`'s doc comment,
and the change description's blast radius.
