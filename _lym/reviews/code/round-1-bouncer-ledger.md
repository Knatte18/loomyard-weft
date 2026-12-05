---
round: 1
ledger:
  - key: plan-kind-docs-name-checks-only
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: fallback-line-prints-empty-language
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 raised two non-gating consistency findings.
F1 maps to `plan-kind-docs-name-checks-only`: the plan kind's descriptions omit the C# card-target seeding.
F2 maps to `fallback-line-prints-empty-language`: the whole-scope fallback line prints a raw empty language.
Neither is gating, so the loop converged.
