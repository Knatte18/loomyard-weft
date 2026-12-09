---
round: 1
ledger:
    - key: fork-one-hour-writes-priced-as-five-minute
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: compaction-counts-ignore-window-and-copies
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: run-start-filter-never-excludes
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: restart-leader-misnamed
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: high-effort-roles-incomplete
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: sonnet-half-price-claim-wrong-for-cache-reads
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: sampled-fan-table-not-from-script
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: summary-idle-gap-figure-is-all-rewrites
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
---
Round 1 mapping: F1 to the fork-write pricing key, F2 to compactions, F3 to the run start filter, F4 to the restart leader,
F5 to high-effort roles, F6 to the Sonnet price claim, F7 to the sampled fan table, F8 to the change description's idle-gap figure.
All eight are open; none has been fixed yet.
