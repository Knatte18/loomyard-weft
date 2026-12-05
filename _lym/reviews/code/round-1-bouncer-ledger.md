---
round: 1
ledger:
  - key: csharp-seeds-not-behind-plan-kind
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: overview-fmt-still-go-only
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: discussion-spec-glyph-unit-go-cs
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: pattern-language-table-exempt-set-langtable
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: summary-blast-radius-too-narrow
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: redundant-isTestFile-test
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: fmt-empty-extension-reason
    rounds: [1]
    status: open
    class: design
    severity: NIT
    fix: mechanical
---

Round 1 raised seven findings, none gating.
F1 awaits the parent's choice between accepting the ungated C# seeds and adding a seeds field to the plan kind.
The rest are local corrections: four doc and description fixes, one redundant test to fold, one refusal wording.
