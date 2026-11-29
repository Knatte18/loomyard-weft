---
round: 1
ledger:
    - key: scenario-restore-of-real-pull-request-unsafe
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: compare-mode-diffs-free-text
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: write-mode-saves-failed-run
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: short-bound-values-and-link-header-stay-literal
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: recorded-transport-failure-replays-other-text
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: tier0-replay-runs-no-subtest
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: recorder-replay-behaviours-uncovered
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: change-order-pinned-with-one-change
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: classifying-headers-dropped
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: path-placeholding-slashed-base-and-equal-owner-repo
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: recorder-401-retry-and-body-read-error
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
---
Round 1 is the first round; every key is new and open.

The weight sits in two places.
The tier3 scenario and contract test can damage or fail to restore a real pull request, save a failed run as the recording, and compare free text.
The recorder and replay do not reproduce some recorded answers (short bound values, headers, transport failures, edge paths),
and several of their behaviours have no tier0 row.
