---
round: 1
ledger:
    - key: turnend-file-unreachable-from-area-tent
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: header-normalisation-duplicated-in-slackengine
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: operator-post-episode-log-flaps
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: testreminderline-duplicates-public-coverage
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
---
Round 1: one BLOCKING design finding (the turn-end file sits in the area relay directory, which the orch's tent cannot reach), plus three LOW findings: duplicated header normalisation, per-post Fail/Recover flapping in the operator-post tracker, and a redundant per-helper test. All are open.
