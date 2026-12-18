---
round: 1
ledger:
  - key: unrun-module-line-reaches-non-none-rows
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: farm-refusal-case-passes-without-refusal-handling
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: nested-module-dirs-fix-untested
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
---

# Round 1

Three findings, all design-class MEDIUM, all open.

- `unrun-module-line-reaches-non-none-rows` (F1): `nestedModuleDirs` keys on the absence of Go's extras, so rows other than `none` are also told to set `gate.scoper` to `go`.
- `farm-refusal-case-passes-without-refusal-handling` (F2): the fake's later up readings are newer than the request, so the case no longer tests that a refusal is honoured.
- `nested-module-dirs-fix-untested` (F3): the new plan rows inject `unrunNested` by hand, so reverting the fix passes every test.
