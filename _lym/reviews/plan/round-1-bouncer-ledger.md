---
round: 1
ledger:
    - key: card13-helpers-in-removed-test-package
      rounds:
        - 1
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: mechanical
    - key: card14-targets-do-not-compile
      rounds:
        - 1
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: design-wrong
    - key: card11-trimmed-mark-clearing
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: card25-emptied-files-and-refusalcase
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: cards16-34-external-test-package-untargeted
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: card11-weighroot-no-table-rows
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: card14-dropped-socket-subtest
      rounds:
        - 1
      status: open
      class: scope
      severity: MEDIUM
      fix: mechanical
    - key: aggregate-goal-no-line-budgets
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: design-wrong
    - key: card3-added-readdir-and-duplicate-rule
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: design-wrong
    - key: card5-producer-cases-misdescribed
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: design-wrong
    - key: card8-sessiondeadline-outside-linux-rig
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: citation-keep-list-misses-cmd-lym-tests
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
---
Round 1 raised twelve findings, all open: two BLOCKING, seven MEDIUM and three LOW.

The two BLOCKING findings come from the test-helper moves in `lymnet/farmserve`: helpers change package or are deleted while later cards still name or call them. The other findings cluster around moved rules (cards 3 and 11), incomplete targets or inventories in the cut and flow cards, and the missing line budgets for the aggregate test-line goal.
