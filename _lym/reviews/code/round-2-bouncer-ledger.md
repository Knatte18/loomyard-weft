---
round: 2
ledger:
  - key: rerender-swallows-render-error
    rounds: [1]
    status: resolved
  - key: promote-help-sketch-depends-on-example
    rounds: [1]
    status: resolved
  - key: render-warning-not-in-result
    rounds: [1, 2]
    status: open
    class: decision
    severity: LOW
    fix: design-wrong
  - key: orch-role-sketch-promote-waits
    rounds: [1]
    status: resolved
  - key: loom-sketch-notice-raddle-upsert-keeps-deps
    rounds: [1]
    status: resolved
  - key: raddle-filing-repoint-adds-waits
    rounds: [1]
    status: resolved
  - key: web-promote-sketch-depends-on
    rounds: [1]
    status: resolved
---
Round 1 opened seven keys. Its BLOCKING key, `rerender-swallows-render-error`, was fixed by making Rerender return its render error again, and round 2's fresh review confirms that fix.
The raddle-wait follow-on gaps are all resolved in round 2: the promote help example, the orch role's promote timing, loom's refused-Sketch notice, the raddle filing repoint and the web promote.
`render-warning-not-in-result` stays open as a LOW `decision` finding (round 2 F1). The parent decides it, and ruling arbiter-r1-38217f already accepts the stderr-only warning, with a follow-up note filed.
