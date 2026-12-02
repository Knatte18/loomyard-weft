---
round: 1
ledger:
    - key: tier-parallel-no-reinterpretation
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: tier-parallel-farm-entry-merges-whole
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: tier-only-refusal-misleading-example-key
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: swap-retry-close-untested
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: swap-doc-overstates-unrecorded-refusals
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: farm-update-record-name-doc-stale
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: blast-radius-names-less-than-diff
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
---
Round 1 is the first round, so no earlier ledger exists.

Keys map to findings as follows: F1 `tier-parallel-no-reinterpretation`, F2 `tier-parallel-farm-entry-merges-whole`,
F3 `tier-only-refusal-misleading-example-key`, F4 `swap-retry-close-untested`, F5 `swap-doc-overstates-unrecorded-refusals`,
F6 `farm-update-record-name-doc-stale`, F7 `blast-radius-names-less-than-diff`.
