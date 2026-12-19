---
round: 1
ledger:
    - key: d7-cost-source-cannot-measure-run
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: d4-options-cannot-remove-capability
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: d2-families-unsettled-criterion-passes-with-no-move
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: deletion-by-cover-undefined-drops-only-test
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: d3-tripwire-bound-misses-new-files
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: d6-recording-with-only-deleted-reader
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: d2-ratchet-entry-removed-under-cap
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: d5-process-count-uncounted-production-exec
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: d5-sandbox-exit-mapping-loses-exec-pin
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: open-risks-item-asks-parent-nothing
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: open-risks-stale-stage-tent-policy
      rounds:
        - 1
      status: open
      class: consistency
      severity: NIT
      fix: mechanical
    - key: d1-bashlookup-both-tables
      rounds:
        - 1
      status: open
      class: consistency
      severity: NIT
      fix: mechanical
    - key: d5-env-file-kind-runs-under-bash
      rounds:
        - 1
      status: open
      class: consistency
      severity: NIT
      fix: mechanical
---
Round 1 opened 13 findings: 1 BLOCKING, 4 MEDIUM, 5 LOW and 3 NIT, with 7 design and 6 consistency.

The five gating ones:

- The measurement D7 prescribes reports only hub tier 2 baselines, so the run cannot produce its before and after tier1 figures.
- The single fake engine D4 proposes cannot express an absent capability, which production detects by type assertion.
- D2 leaves open which rules must become pure functions, and a run that moves none still passes.
- "Cover" is undefined for the deletions in D5 and D6, so a rule can lose its only catching test.
- D3's tripwire bound does not reach the new files D2 creates.

The rest are local corrections.
