---
round: 1
ledger:
  - key: index-order-test-uses-producing-table
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: summary-claims-every-file-points-to-heddle
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: pattern-background-operator-layer-names-only-heddle
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 is the first round; there is no prior ledger.

- `index-order-test-uses-producing-table` (F1): `TestRenderBoltFiles` builds the expected order of the index sections from `targetViews`, which `overviewText` also iterates, so a reordered view passes by construction. The fix is to check against a literal list of file names.
- `summary-claims-every-file-points-to-heddle` (F2): `_lym/landing/summary.md` says every file points back to `HEDDLE.md`, but `ORCH.md`'s intro points only to `SESSION-PROMPTS.md`.
- `pattern-background-operator-layer-names-only-heddle` (F3): `pattern/PATTERN-heddle-instructions.md:18` names only `HEDDLE.md` as leaving the operator layer out, while every file `BoltFiles` lists now does.

None of the three gates the loop: the round converged.
