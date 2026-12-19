---
round: 2
ledger:
    - key: d2-extraction-call-sequence-unproven
      rounds:
        - 1
        - 2
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: d7-deletes-scrubbed-state-recovery-test
      rounds:
        - 1
      status: resolved
    - key: d7-deletes-reedcli-remove-detach-table
      rounds:
        - 1
      status: resolved
    - key: d6-flows-no-process-global-rule
      rounds:
        - 1
        - 2
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: d6-folded-smokes-chdir-in-cwd-guarded-file
      rounds:
        - 1
      status: resolved
    - key: d6-crash-recovery-fate-deferred
      rounds:
        - 1
      status: resolved
    - key: d4-shared-server-allows-server-wide-writes
      rounds:
        - 1
        - 2
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: d7-critical-definition-departs-from-test-economy
      rounds:
        - 1
        - 2
      status: open
      class: consistency
      severity: MEDIUM
      fix: design-wrong
    - key: acceptance-remaining-tests-list-excludes-kept
      rounds:
        - 1
      status: resolved
    - key: d5-tier2-files-without-family
      rounds:
        - 1
      status: resolved
    - key: d5-sole-strand-kept-and-folded
      rounds:
        - 1
      status: resolved
    - key: d8-before-figures-unpinned
      rounds:
        - 1
      status: resolved
---
Round 1 raised twelve findings. Round 2 resolved eight of their keys and left four open.

- **D2 sequence pins:** each extraction now names a pin, but the dead-holder reclaim and generation pins do not reach their decisions, Open risks defers facts the code already answers, and the tmuxrec sentence is false.
- **D7 critical list:** the definition is fixed, but three faults that meet it are missing, and their tests have no stated destination in D6.
- **Process-global state:** the logger capture is missing from the serial rules in D5 and D6.
- **Server-wide tmux scope:** the sharing rule is accepted; only the pin for the tmux fact and the boot-write sites are missing.
