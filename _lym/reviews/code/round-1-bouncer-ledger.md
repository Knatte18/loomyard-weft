---
round: 1
ledger:
  - key: hardener-tree-scope-assertion-dropped
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: queue-subtests-kept-beyond-d3
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: pawlwiring-hand-built-branch-ref
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 opened three keys.

- `hardener-tree-scope-assertion-dropped` (F1): `wiringHardenerRecipe` no longer asserts the `harden-burler-fix` tree scope, leaving the hardener branch of `recipeTrees` without a test.
  This is the one gating key.
- `queue-subtests-kept-beyond-d3` (F2): two subtests survive that D3 drops, on the writer's own decision.
  Its resolution is the parent's ruling, which may amend the decision record.
- `pawlwiring-hand-built-branch-ref` (F3): one `refs/heads/` join remains beside `loomcore.LocalBranchRef`.
