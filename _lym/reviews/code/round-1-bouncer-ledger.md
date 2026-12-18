---
round: 1
ledger:
    - key: reconcile-notice-key-missing-module
      rounds:
        - 1
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: mechanical
    - key: aliased-or-anchored-lints-mishandled
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: null-lints-value-not-carried
      rounds:
        - 1
      status: open
      class: design
      severity: NIT
      fix: mechanical
---
Round 1 raised three findings, all in `AddCommentsLintToBurlerFix` in `internal/gateslot/reinterpret.go`.

- F1 maps to `reconcile-notice-key-missing-module`.
- F2 maps to `aliased-or-anchored-lints-mishandled`.
- F3 maps to `null-lints-value-not-carried`.
