---
round: 1
ledger:
    - key: show-reads-anchor-under-hub
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: no-test-for-show-link-boundary
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: contract-doc-says-same-ruleset-as-running-area
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: doc-socket-list-omits-farm-dir
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: task-flag-accepts-non-task-directories
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: contract-test-should-be-subtest
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: home-folder-refusal-worded-too-wide
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
---
Round 1 is the first round, so no earlier ledger exists.
Seven findings are open.
The gating ones are the host-boundary read in `describeSession` (BLOCKING) and its missing test (MEDIUM).
The rest are LOW doc wording, `--task` validation, and test placement.
