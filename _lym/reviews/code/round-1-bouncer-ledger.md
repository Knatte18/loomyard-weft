---
round: 1
ledger:
  - key: bug-entry-fragment-contradicts-prose-only-pass
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: recipe-red-first-comment-omits-prose-only-pass
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 found the gate behaviour matching the amended board entry.
What it left open is stale wording around the new prose-only pass:

- The darn bug-entry fragment (`contracts/stencils/darn/darn-fragment-bug-entry.md`) still states its test requirement and its Root-Cause paragraph without the prose-only exception (F1).
- The comment above the `red-first` row in `contracts/recipes/darn-recipe.yaml` lists the ways the gate passes and omits the new one (F2).
