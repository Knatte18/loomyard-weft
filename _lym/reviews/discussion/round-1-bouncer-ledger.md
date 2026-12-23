---
round: 1
ledger:
  - key: d3-wait-on-beam-member-starts-early
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: d4-start-conditions-stale-after-lock-wait
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: d4-d5-stop-loses-to-caused-outcome
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: d4-d5-d10-process-ends-wrong-facts
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: d2-config-guard-misses-editor-path
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: d6-script-passes-as-operator
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: d9-running-lock-blocks-board-rewrites
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: d9-done-action-edit-makes-draft
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: d4-untracked-file-fails-deploy
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: d3-front-task-action-wait-cycle
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: design-wrong
  - key: d6-operator-stamp-outlives-release
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: design-wrong
  - key: d5-reexec-wait-unbounded
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: design-wrong
  - key: d10-stop-on-other-machine-undefined
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: design-wrong
  - key: d4-pusher-parent-reset-blocked-by-runner
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: constraint-script-self-deadlock-unstated
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: d4-scope-start-failure-unstated
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: acceptance-three-behaviors-without-criterion
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
---

Round 1 opened 17 keys: 9 MEDIUM and 8 LOW, none BLOCKING.
The reviewer held that no finding overturns a decision.
The findings are missing cases, wrong facts about existing code and unstated bounds.

The MEDIUM ones cluster in four places:
the start conditions of an action (beam members, staleness after the lock wait, untracked files),
its state changes (stop against outcome, edits of done and running actions),
the facts on how processes end,
and who passes as the operator (editor path, the script itself).
