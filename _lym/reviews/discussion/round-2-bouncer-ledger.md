---
round: 2
ledger:
    - key: goto-guards-move-into-loomcore
      rounds:
        - 1
      status: resolved
    - key: parallel-tasks-share-files
      rounds:
        - 1
      status: resolved
    - key: bar-patterns-select-unowned-test-files
      rounds:
        - 1
      status: resolved
    - key: records-task-false-premises
      rounds:
        - 1
      status: resolved
    - key: hub-copy-cleanup-path-missing
      rounds:
        - 1
      status: resolved
    - key: leftover-pusher-cause-misstated
      rounds:
        - 1
      status: resolved
    - key: cleanup-sleep-vs-tier1-sleep-bar
      rounds:
        - 1
      status: resolved
    - key: admitted-test-entries-exclude-wiring-methods
      rounds:
        - 1
      status: resolved
    - key: loomcli-own-git-reads-list-wrong
      rounds:
        - 1
      status: resolved
    - key: aim2-in-process-reads-unanswered
      rounds:
        - 1
      status: resolved
    - key: ordering-against-other-runs
      rounds:
        - 1
      status: resolved
    - key: template-fold-touches-tier2-files
      rounds:
        - 1
      status: resolved
    - key: dependency-table-contradicts-added-entries
      rounds:
        - 2
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: mechanical
---
Round 1 opened twelve findings, on the task split, the shared hub-copy cleanup, D9's admitted test entries, several misstated facts about the code and two questions for the parent.
The round 2 review reports all twelve resolved in the text or settled by added entries.

The two parent questions (the board entry's aim 2, and the order against `run-machinery-core` and `autonomy-two-levels`) are answered by added entries.
What remains is that the record's body has not taken those answers in: D1's `depends_on` column, its Rationale, the D1 acceptance bullet, the two `## Open risks` bullets and Q1 and Q7 in the support log.
That is tracked under its own key, separate from the answered question.
