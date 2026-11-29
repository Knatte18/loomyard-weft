---
round: 2
ledger:
  - key: dag-edges-miss-overlapping-refs
    rounds: [1]
    status: resolved
  - key: reentry-regroups-stopped-batch
    rounds: [1]
    status: resolved
  - key: batch-stencil-runs-verify-line-directly
    rounds: [1]
    status: resolved
  - key: bench-measurements-not-made
    rounds: [1, 2]
    status: open
    class: decision
    severity: MEDIUM
    fix: mechanical
  - key: summary-names-board-note
    rounds: [1]
    status: resolved
  - key: summary-blast-radius-too-narrow
    rounds: [1]
    status: resolved
  - key: batch-number-order-claim-false
    rounds: [1]
    status: resolved
  - key: webster-docs-claim-plan-card-order
    rounds: [1]
    status: resolved
  - key: incomplete-reads-entry-fails-report
    rounds: [1]
    status: resolved
  - key: multiline-reads-forge-journal-heading
    rounds: [1]
    status: resolved
  - key: affinity-ignores-shared-uses-files
    rounds: [1]
    status: resolved
  - key: untested-journal-reads-wiring
    rounds: [1]
    status: resolved
  - key: untested-skip-over-budget-candidate
    rounds: [1]
    status: resolved
  - key: untested-cited-decision-dedup-order
    rounds: [1]
    status: resolved
  - key: untested-own-batch-excluded-from-used-cards
    rounds: [1]
    status: resolved
  - key: untested-blank-journal-and-empty-record-path
    rounds: [1]
    status: resolved
---

Round 2 resolved every round 1 item but the missing bench measurements,
including the dag edges, the regrouping of a stopped batch and the batch stencil's Verify line.
The measurements remain a `decision` item that only the run's parent can rule on:
accept the deferral and file them as a follow-up, or have the bench run made and its figures added to the change description.
Round 2 raised no new finding.
