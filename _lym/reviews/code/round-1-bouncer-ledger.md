---
round: 1
ledger:
  - key: goal-mark-ignores-budget-above
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: goal-mark-stopped-while-last-run-works
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: goal-page-render-time-omits-hours-used
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: goal-test-comments-miss-new-checks
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
  - key: goalmark-comment-names-other-type
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 raised five findings, all new.
The review reports that the diff makes the change the board entry asks for, with `tier0` passing on the boardengine, boardcli and hubview packages, and no page opened in a browser.

The one gating finding is that a goal project's mark leaves out a used-up budget of an approved goal project above it.
The other design finding is that the mark says the goal is stopped while the last allowed run or evaluation still works.
The rest concern the wording of the render-time line and of comments.
