---
round: 1
ledger:
    - key: creelcli-flow-shared-daemon-per-hub
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: deletion-bound-misses-subtests
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: boardtest-cap-zero-after-sync-merge
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: d3-move-families-unchecked
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: d3-creelcli-families-nonexistent
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: skip-bypass-fold-drops-writer-branches
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: creelcli-no-external-test-package
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: builder-cap-bound-misses-git-paths
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: file-length-ratchet-outside-scope
      rounds:
        - 1
      status: open
      class: scope
      severity: MEDIUM
      fix: mechanical
    - key: d9-known-holders-incomplete
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: moved-wait-rules-leave-wakeups-scan
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: package-costs-row-not-tied-to-run
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: internal-table-tests-admitting-rule
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: exported-api-vs-helper-deletion
      rounds:
        - 1
      status: open
      class: consistency
      severity: NIT
      fix: mechanical
    - key: support-log-ordering
      rounds:
        - 1
      status: open
      class: consistency
      severity: NIT
      fix: mechanical
---
Round 1 is the first round, with no earlier ledger.
The open design work falls in three groups.
The first is the test-merge design: how creelcli's flow shares hubs, where the merged board sync flow lives, and which package creelcli's flows sit in.
The second is the bounds on the cut: the deletion map and the builder caps.
The third is the list of rules to move in D3, which names families that are already pure or do not exist, and folds skip-branch cases under a test that does not reach them.
The remaining entries are local corrections.
