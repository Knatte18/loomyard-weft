---
round: 1
ledger:
    - key: beam-land-no-agent-session-refusal
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: beam-ready-opens-pr-against-github-auth
      rounds:
        - 1
      status: open
      class: decision
      severity: BLOCKING
      fix: design-wrong
    - key: land-beam-awaiting-reopens-closed-episode
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: board-run-settings-merge-in-not-reconciled
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: template-still-offers-merge-in
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: merge-task-mark-untested
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: refusal-after-review-wait-untested
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: docs-say-beam-lands-with-no-review
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: ready-way-forward-omits-merge-into-parent
      rounds:
        - 1
      status: open
      class: scope
      severity: LOW
      fix: mechanical
    - key: wrapped-pr-refusals-omit-ready-again
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: ready-changes-closed-pr-before-refusing
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: parent-of-chain-merge-mark-mistakes-task-pair
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: value-list-literal-in-finalize-pr
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: untested-review-path-branches
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
---
Round 1 raised fourteen findings and no earlier ledger exists.
The two BLOCKING ones need a ruling or a contract change: `lym beam land` admits any agent session although a review ends only on the operator's word, and `lym beam ready` opens and updates a pull request against the github-auth entry.
The rest are local: a closed landing episode reopened, a stale merge-in on the board and in the template, two missing tests, doc drift, and a few untested branches.
Findings F1 to F14 map in order to the keys above.
