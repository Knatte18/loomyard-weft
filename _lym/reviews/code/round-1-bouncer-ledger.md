---
round: 1
ledger:
    - key: deleted-tests-took-uncovered-engine-behaviour
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: pattern-single-repo-hub-names-deleted-test
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: one-test-per-action-kind-goal-not-reached
      rounds:
        - 1
      status: open
      class: decision
      severity: MEDIUM
      fix: design-wrong
    - key: doc-and-cap-header-claim-shape-tree-lacks
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: cap-test-passes-on-zero-count
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: summary-overstates-table-flattening
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
---
Round 1 raised six findings, F1 to F6, in the order of the keys above.
F1 is the one gating finding: five deleted engine tests pinned behaviour no `fabriccore` row asserts.
F3 is for the run's parent and needs no code change.
The rest are doc, description and guard corrections whose text fixes the result.
