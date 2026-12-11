---
round: 1
ledger:
    - key: rerender-swallows-render-error
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: promote-help-sketch-depends-on-example
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: render-warning-not-in-result
      rounds:
        - 1
      status: open
      class: decision
      severity: MEDIUM
      fix: design-wrong
    - key: orch-role-sketch-promote-waits
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: loom-sketch-notice-raddle-upsert-keeps-deps
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: raddle-filing-repoint-adds-waits
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: web-promote-sketch-depends-on
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
---
Round 1 opened seven keys.
The gating one is `rerender-swallows-render-error` (F1): with the render failure now logged and dropped inside the board critical section, `Rerender` and `lym board rerender` report success on a failed render, and `refreshBoardAfterWrite` in configcli loses its failure branch. The fix changes Rerender's contract back to returning the render error, so it needs a fresh review.
`render-warning-not-in-result` (F3) is a parent decision: stderr-only warning versus a warning carried in write reports and the CLI's `warning` key.
The rest are follow-on gaps of the new raddle-wait rule: the promote help example (F2), the orch role's promotion hold (F4), loom's refused-Sketch notice (F5), the raddle filing repoint (F6) and the web promote (F7).
