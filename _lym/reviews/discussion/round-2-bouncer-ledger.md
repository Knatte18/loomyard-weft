---
round: 2
ledger:
  - key: d3-wait-on-beam-member-starts-early
    rounds: [1]
    status: resolved
  - key: d4-start-conditions-stale-after-lock-wait
    rounds: [1]
    status: resolved
  - key: d4-d5-stop-loses-to-caused-outcome
    rounds: [1]
    status: resolved
  - key: d4-d5-d10-process-ends-wrong-facts
    rounds: [1]
    status: resolved
  - key: d2-config-guard-misses-editor-path
    rounds: [1]
    status: resolved
  - key: d6-script-passes-as-operator
    rounds: [1]
    status: resolved
  - key: d9-running-lock-blocks-board-rewrites
    rounds: [1]
    status: resolved
  - key: d9-done-action-edit-makes-draft
    rounds: [1]
    status: resolved
  - key: d4-untracked-file-fails-deploy
    rounds: [1]
    status: resolved
  - key: d3-front-task-action-wait-cycle
    rounds: [1]
    status: resolved
  - key: d6-operator-stamp-outlives-release
    rounds: [1]
    status: resolved
  - key: d5-reexec-wait-unbounded
    rounds: [1]
    status: resolved
  - key: d10-stop-on-other-machine-undefined
    rounds: [1]
    status: resolved
  - key: d4-pusher-parent-reset-blocked-by-runner
    rounds: [1]
    status: resolved
  - key: constraint-script-self-deadlock-unstated
    rounds: [1]
    status: resolved
  - key: d4-scope-start-failure-unstated
    rounds: [1]
    status: resolved
  - key: acceptance-three-behaviors-without-criterion
    rounds: [1]
    status: resolved
---

Round 1 opened 17 keys (9 MEDIUM, 8 LOW): missing cases, wrong facts about existing code and unstated bounds, none overturning a decision.
Round 2 resolved all 17 and raised no finding.

Round 2 was incremental and noted smaller defects under its `## Rejected` list without raising them.
The ones it calls MEDIUM are the merge that drops waits and holds, the landings owed by a dead batch leader's move mark, and the unbounded parent lock wait.
None is a ledger key.
