---
round: 1
ledger:
  - key: template-literal-import-argument-adds-no-edge
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: jsx-closing-tag-lexed-as-regex
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: shared-extends-base-read-as-empty
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: configdir-template-resolves-to-no-file
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: baseurl-resolves-unmatched-bare-specifier
    rounds: [1]
    status: open
    class: decision
    severity: LOW
    fix: mechanical
  - key: derivediff-composition-untested
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: blast-radius-understated
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 raised only LOW findings.
Most are gaps in the TypeScript import reader and `tsconfig` handling that can narrow the derived scope past a file.
The rest are the untested `DeriveDiff` composition, the understated blast radius,
and the `baseUrl` resolution of bare specifiers, which waits on the parent's choice to keep or drop it.
