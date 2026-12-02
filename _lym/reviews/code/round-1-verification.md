---
round: 1
entries:
  - key: tier-parallel-no-reinterpretation
    status: closed
    finding: F1
    reason: "8bb6384c9 adds FarmTierParallelPerFarmReinterpretationID and FlagFarmTierParallelPerTier in internal/gateslot/reinterpret.go, which flags each non-mapping gate.farm.tier_parallel entry with the per-farm way forward, never rewrites, and is appended to the gate entry's Reinterpretations in internal/configreg/configreg.go:162; 39b8f1674 and 555a367d4 only reword it."
---
