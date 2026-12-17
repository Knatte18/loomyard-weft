---
round: 1
ledger:
  - key: goto-guards-move-into-loomcore
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: parallel-tasks-share-files
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: bar-patterns-select-unowned-test-files
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: records-task-false-premises
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: hub-copy-cleanup-path-missing
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: leftover-pusher-cause-misstated
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: cleanup-sleep-vs-tier1-sleep-bar
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: admitted-test-entries-exclude-wiring-methods
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: loomcli-own-git-reads-list-wrong
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: aim2-in-process-reads-unanswered
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: ordering-against-other-runs
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: template-fold-touches-tier2-files
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 opened twelve findings and there is no earlier ledger.

The design findings cluster in two places.
The task split is one: the guard move in D3, files shared between parallel tasks, and test files that a bar's pattern selects but no task owns.
The shared hub-copy cleanup is the other: D2 names a path that does not exist, and its polling may break D10's tier1 sleep bar.
D9's admitted test entries also leave out methods that D5's kept steps use.

The consistency findings are wrong statements of fact about the code (D6, the await-pusher cause, D8's read list) and one conflict between D2 and D7 over the tier2 files.

Two questions wait on the run's parent: whether D8 answers the board entry's aim 2, and how to order this work against `run-machinery-core` and `autonomy-two-levels`.
