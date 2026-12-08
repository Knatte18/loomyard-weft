---
round: 1
ledger:
  - key: empty-share-tier-runs-whole
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: shared-type-change-narrows
    rounds: [1]
    status: open
    class: decision
    severity: BLOCKING
    fix: design-wrong
  - key: gate-key-constants-declared-twice
    rounds: [1]
    status: open
    class: consistency
    severity: BLOCKING
    fix: mechanical
  - key: low-risk-move-reaches-all-scope-keys
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: design-wrong
  - key: finalize-narrowing-ignores-high-risk
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: design-wrong
  - key: dotnet-tier-builds-with-no-selected-class
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: scope-all-texts-omit-risk-moves
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: reinterpretation-flags-unmoved-risk-keys
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
---

Round 1 is the first round.
Its findings concern how far the landing gate's narrowing reaches: which tiers, keys and changes narrow or stay whole.
The rest are duplicated key-name constants, stale descriptions and over-broad reinterpretation flags.
Two findings, on shared types and on .NET tiers with no selected class, ask for the parent's choice.
