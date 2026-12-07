---
round: 1
ledger:
  - key: typescript-dollar-identifier-rename
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: typescript-decorator-rename-swap
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: summary-malformed-directory-glyph
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: seed-test-malformed-directory-glyph
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: planparser-doc-none-kind-seeding
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 raised two MEDIUM defects in how a TypeScript Rename derives its new declaration head in `internal/planglyph/handle.go`:
`$` in identifiers, and decorators that hold the member's name.
It also raised three LOW text and test inconsistencies: two malformed directory self glyph spellings and a stale package doc sentence.
