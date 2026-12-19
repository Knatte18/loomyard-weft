---
round: 1
ledger:
    - key: neve-tier2-reported-unavailable
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: neve-cpu-cells-missing
      rounds:
        - 1
      status: open
      class: scope
      severity: MEDIUM
      fix: mechanical
    - key: tier1-comparison-omits-network-module
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: tier1-host-test-count-gap-unexplained
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: compared-call-ids-not-named
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
---
Round 1 opened five findings, all on `docs/research/bench-tier-times-neve-septim.md`, two of them also touching `_lym/landing/summary.md`.
Two gate the loop: the missing Neve tier 2 figure and the unstated set-up difference in the tier 1 comparison.
The other three are the empty Neve CPU cells, the unexplained test-count gap between hosts and the unnamed call ids.
