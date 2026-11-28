---
round: 1
ledger:
    - key: batch-lands-unaccepted-fixer-change
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: queue-tests-stand-in-module-seams
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: run-batchable-while-own-fixer-works
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: backstop-lands-rejoined-entry
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: orch-landing-halts-describes-removed-flow
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: batch-membership-and-outcomes-untested
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: batch-safety-stops-untested
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: further-queue-behaviours-untested
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: detached-leader-skipped-by-origin-reconcile
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: design-wrong
    - key: pruned-chain-commit-blocks-lock-takers
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: flaky-record-wording-ignores-batch-gate
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: lym-files-cache-list-incomplete
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: package-tree-misses-landingqueue
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: stand-in-exception-named-incompletely
      rounds:
        - 1
      status: open
      class: consistency
      severity: NIT
      fix: mechanical
---
Round 1 opened every key above.
The open gating work is in three areas:
which runs a batch may take and what outcome their entries get,
the queue tests' use of seams that other modules answer,
and missing coverage of batch routing and safety stops.
The rest is documentation drift and two narrow failure paths, in origin reconcile and in the move mark's backstop.
