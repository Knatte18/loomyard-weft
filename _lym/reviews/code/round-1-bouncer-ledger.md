---
round: 1
ledger:
  - key: config-layers-background-stale-account-lookup
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: helddaccount-no-write-doc-inexact
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: listing-integration-test-repeats-tier0-corner
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 raised three consistency findings.
F1 (config-layers background still describes the removed per-task lookup) maps to the first key.
F2 (`HeldAccount` doc says it writes nothing while Claude's implementation may seed the registry) maps to the second.
F3 (tier-1 listing test repeats the unlettered corner pinned at tier 0) maps to the third.
Each fix is a local text or test-row change the finding already spells out.
No finding is gating, so the loop converges.
