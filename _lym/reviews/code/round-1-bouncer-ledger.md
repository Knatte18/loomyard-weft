---
round: 1
ledger:
  - key: leak-recognition-beside-other-package-causes
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: spent-halt-claims-earlier-failure-after-current-turns
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: halt-names-repair-change-that-does-not-exist
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: rerun-targets-narrow-test
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 opened every key above.
The gating pair concerns two predicates that read looser than what they claim.
One is the recognition of a package failure whose only cause is a leaked process, in `internal/gateslot`.
The other is the condition under which a spent halt in `internal/landingshed` attributes the attempts to an earlier failure.
The two LOW keys are the halt's wording when the fixer committed nothing, and a narrow test overlapping a broad table.
