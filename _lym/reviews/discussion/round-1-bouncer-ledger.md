---
round: 1
ledger:
    - key: d2-extraction-call-sequence-unproven
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: d7-deletes-scrubbed-state-recovery-test
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: d7-deletes-reedcli-remove-detach-table
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: d6-flows-no-process-global-rule
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: d6-folded-smokes-chdir-in-cwd-guarded-file
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: d6-crash-recovery-fate-deferred
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: d4-shared-server-allows-server-wide-writes
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: d7-critical-definition-departs-from-test-economy
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: design-wrong
    - key: acceptance-remaining-tests-list-excludes-kept
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: d5-tier2-files-without-family
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: design-wrong
    - key: d5-sole-strand-kept-and-folded
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: d8-before-figures-unpinned
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
---
Round 1 is the first round, with no prior ledger.
The open findings fall into four groups.

- **Proof of behaviour preservation:** the D2 extractions have no named test that holds their tmux calls.
- **Coverage lost by the cut:** D7 deletes the recovery from a removed `reed.json` and the reedcli `remove --detach` table, and its definition of critical differs from the test-economy rule.
- **Safety of the merged flows:** process-global state, working-directory changes and server-wide tmux writes are not bounded, and one smoke test's fate is deferred.
- **Record precision:** the list of remaining tests, the D5 family placement, the sole-strand test and the D8 before figures.
