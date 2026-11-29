---
round: 1
ledger:
  - key: dag-edges-miss-overlapping-refs
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: reentry-regroups-stopped-batch
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: batch-stencil-runs-verify-line-directly
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: bench-measurements-not-made
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: mechanical
  - key: summary-names-board-note
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: summary-blast-radius-too-narrow
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: batch-number-order-claim-false
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: webster-docs-claim-plan-card-order
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: incomplete-reads-entry-fails-report
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: design-wrong
  - key: multiline-reads-forge-journal-heading
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: affinity-ignores-shared-uses-files
    rounds: [1]
    status: open
    class: scope
    severity: LOW
    fix: design-wrong
  - key: untested-journal-reads-wiring
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: untested-skip-over-budget-candidate
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: untested-cited-decision-dedup-order
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: untested-own-batch-excluded-from-used-cards
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: untested-blank-journal-and-empty-record-path
    rounds: [1]
    status: open
    class: design
    severity: NIT
    fix: mechanical
---

Round 1 is the first round, so every entry is new.
The gating items are the dag batchifier's dependency edges, the regrouping of a stopped batch on re-entry,
and the batch stencil's wording for a card's Verify line.
The missing bench measurements are a `decision` item for the run's parent to rule on.
The rest are change-description and doc claims, report and journal handling, grouping affinity and test coverage.
