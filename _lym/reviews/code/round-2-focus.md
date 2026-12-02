---
round: 2
focus:
  - "internal/gateslot/config.go decodeFarmTierParallel and internal/configreg/configreg.go gate entry: the diff reshapes gate.farm.tier_parallel from tier-to-count to farm-machine-to-tier-to-count. Settle whether a hub file in the old shape is met by a configreg.Reinterpretation carrying a way forward, or by a Pattern-Departure trailer naming PATTERN-config-layers."
  - "internal/gateslot/config.go decodeFarmTierParallel and internal/yamlengine/layers.go Merge: layers carry each open-map entry whole. Settle whether a machine-layer override of one tier's count for a farm keeps the lower layer's other tier counts for that farm, or whether docs/gate-farm.md, the gateslot doc.go and the template.yaml comment state that a farm's entry replaces its whole tier mapping."
  - "The refusal text decodeFarmTierParallel raises for a tier-only entry, and its row in internal/gateslot/config_test.go: settle whether the example key names a farm machine where a farm machine belongs and a tier where a tier belongs."
  - "internal/farmserve/update.go swap, await and begin, with internal/farmserve/update_test.go: swap returns a retry time after its two rename failures and await closes the caller's connection at it. Settle whether a test fails when that close is dropped or the retry time is zero."
  - "Doc comments of swap in internal/farmserve/update.go and FarmUpdateRecordName in internal/lymdirs/dirs.go, and the Blast radius line of _lym/landing/summary.md: settle whether each states what the code does, including that probe's chmod failure is recorded for good, that the record keeps a bounded list of refused builds, and that an older build's gate config load fails on a per-farm entry."
---

Focus lists places to look; every other part of the range stays in scope as usual.
