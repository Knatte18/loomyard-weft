---
round: 2
ledger:
    - key: creelcli-flow-shared-daemon-per-hub
      rounds:
        - 1
        - 2
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: deletion-bound-misses-subtests
      rounds:
        - 1
      status: resolved
    - key: boardtest-cap-zero-after-sync-merge
      rounds:
        - 1
      status: resolved
    - key: d3-move-families-unchecked
      rounds:
        - 1
      status: resolved
    - key: d3-creelcli-families-nonexistent
      rounds:
        - 1
      status: resolved
    - key: skip-bypass-fold-drops-writer-branches
      rounds:
        - 1
        - 2
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: creelcli-no-external-test-package
      rounds:
        - 1
        - 2
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: builder-cap-bound-misses-git-paths
      rounds:
        - 1
      status: resolved
    - key: file-length-ratchet-outside-scope
      rounds:
        - 1
      status: resolved
    - key: d9-known-holders-incomplete
      rounds:
        - 1
      status: resolved
    - key: moved-wait-rules-leave-wakeups-scan
      rounds:
        - 1
      status: resolved
    - key: package-costs-row-not-tied-to-run
      rounds:
        - 1
      status: resolved
    - key: internal-table-tests-admitting-rule
      rounds:
        - 1
      status: resolved
    - key: exported-api-vs-helper-deletion
      rounds:
        - 1
      status: resolved
    - key: support-log-ordering
      rounds:
        - 1
      status: resolved
---
Round 1 left open the test-merge design, the bounds on the cut, the list of rules D3 moves, and some local corrections.
Round 2 closes most of them and leaves three.

- **Shared creelcli daemon (D5):** reopened. The replacement split shares a hub on the paths `CreelGeometry` derives, but a daemon also holds per-rig start state and one journal id counter, and D5 still leaves finding the affected steps to Plan.
- **Skip branches (D3):** still open. The cited branches are not the one the `BOARD_SKIP_PUSH` case reaches, and the `t.Setenv` rows' parallelism constraint is unstated.
- **creelcli builders (D4):** still open, under the key first raised about the test package. The reviewer now reports that D4 deletes "the two `internal/creelcli` rigs" without naming them, while it keeps the smoke helpers.
