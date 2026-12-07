---
round: 1
ledger:
    - key: overview-autonomy-table-missing-nudge-await
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: nudge-reply-activity-records-false-settle
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: piecer-nudge-path-remains-for-unnudged-stops
      rounds:
        - 1
      status: open
      class: decision
      severity: MEDIUM
      fix: design-wrong
    - key: paused-time-spends-nudge-wait
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: level-drop-loses-nudge-outcome
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: orch-role-lacks-dobby-nudge-line
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
---
Round 1 raised the first findings on the dobby's nudge-before-chase step.
The central one is that the settle condition reads the stall's disappearance as the run moving,
although the agent's own reading or answering of the nudge removes the stall.
The scope question on which stops get a dobby nudge first is the parent's to rule.
