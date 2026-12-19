---
round: 1
ledger:
  - key: card13-triagestart-refusals-dropped
    rounds: [1]
    status: open
    class: decision
    severity: BLOCKING
    fix: design-wrong
  - key: card5-writer-flow-rows-lose-checks
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
  - key: card15-hookwake-decision-left-inline
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: design-wrong
  - key: redundancy-report-cannot-prove-subtest-cuts
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: no-after-edge-to-card1-figures
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: card19-shared-hub-strand-listing
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: card14-unreadable-pane-fact-narrowed
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: card25-refused-post-reaction-deleted
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
  - key: card12-pattern-repoint-unnamed
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: boardengine-shared-helper-lists
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: card12-strand-helpers-omitted
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: new-tests-no-tier-file-named
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: card4-boardtest-doc-build-tag-claim
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: card3-merge-row-left-to-research
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: card17-rig-builder-claims
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: card14-wayforward-computed-early
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: design-wrong
  - key: card23-joined-error-order
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: design-wrong
  - key: card16-orch-hold-row-unreachable
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: card5-export-test-header
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
  - key: card5-emptied-test-files
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 opened 20 keys, one per finding, F1 to F20 in the order listed above. There is no earlier ledger.

Two themes recur inside the round. First, cuts whose rules may end with no holder: the card 13 refusals, the card 5 rows, the card 15 hook wake, the card 25 refused post, and the proof the redundancy report is asked to give. Second, pure-rule extractions that shift behaviour: the card 14 facts and way forward, and the card 23 error order.

The review did not read all the deleted tests, `TestCLI` or the `TestCreelCLI` subtest bodies whole.
