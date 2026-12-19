---
round: 2
ledger:
    - key: card13-triagestart-refusals-dropped
      rounds:
        - 1
      status: resolved
    - key: card5-writer-flow-rows-lose-checks
      rounds:
        - 1
      status: resolved
    - key: card15-hookwake-decision-left-inline
      rounds:
        - 1
      status: resolved
    - key: redundancy-report-cannot-prove-subtest-cuts
      rounds:
        - 1
      status: resolved
    - key: no-after-edge-to-card1-figures
      rounds:
        - 1
      status: resolved
    - key: card19-shared-hub-strand-listing
      rounds:
        - 1
      status: resolved
    - key: card14-unreadable-pane-fact-narrowed
      rounds:
        - 1
      status: resolved
    - key: card25-refused-post-reaction-deleted
      rounds:
        - 1
      status: resolved
    - key: card12-pattern-repoint-unnamed
      rounds:
        - 1
      status: resolved
    - key: boardengine-shared-helper-lists
      rounds:
        - 1
      status: resolved
    - key: card12-strand-helpers-omitted
      rounds:
        - 1
      status: resolved
    - key: new-tests-no-tier-file-named
      rounds:
        - 1
      status: resolved
    - key: card4-boardtest-doc-build-tag-claim
      rounds:
        - 1
      status: resolved
    - key: card3-merge-row-left-to-research
      rounds:
        - 1
      status: resolved
    - key: card17-rig-builder-claims
      rounds:
        - 1
      status: resolved
    - key: card14-wayforward-computed-early
      rounds:
        - 1
      status: resolved
    - key: card23-joined-error-order
      rounds:
        - 1
      status: resolved
    - key: card16-orch-hold-row-unreachable
      rounds:
        - 1
      status: resolved
    - key: card5-export-test-header
      rounds:
        - 1
      status: resolved
    - key: card5-emptied-test-files
      rounds:
        - 1
      status: resolved
    - key: card5-replayer-rows-in-parallel-group
      rounds:
        - 2
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: mechanical
---
Round 1 opened 20 keys (F1 to F20). Round 2 reports all of them resolved. The first, the card 13 and TestTriageStart refusals, was settled by a parent entry added after Discussion that keeps all six refusals as rows.

Round 2 opened one key (F21): card 5 puts the rows that swap the process-wide board replayer and the process logger into the parallel group, against PATTERN-test-speed. The reviewer found no interleaving that fails it today. The fix is stated in full by the finding: run those rows serially, outside the parallel group.

Round 2 also listed observations it did not raise, on cards 3, 4, 9, 11 and 12. None is a finding, so none has a key.
