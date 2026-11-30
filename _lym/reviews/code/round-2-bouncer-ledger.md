---
round: 2
ledger:
  - key: hub-max-runs-config-category
    rounds: [1]
    status: resolved
  - key: hubslots-counts-done-runs
    rounds: [1]
    status: resolved
  - key: overshoot-bound-statement-false
    rounds: [1]
    status: resolved
  - key: merge-danger-understated
    rounds: [1]
    status: resolved
  - key: hub-read-startready-test-rows-missing
    rounds: [1]
    status: resolved
  - key: hub-cap-side-behaviour-test-rows-missing
    rounds: [1]
    status: resolved
  - key: failed-hub-read-blanks-dobby-view
    rounds: [1]
    status: resolved
  - key: failed-hub-read-skips-rest-of-tick
    rounds: [1]
    status: resolved
  - key: unresolved-owner-fails-hub-count
    rounds: [1]
    status: resolved
  - key: hub-cap-placement-in-settings-table
    rounds: [1, 2]
    status: open
    class: scope
    severity: LOW
    fix: mechanical
  - key: front-task-exempt-from-hub-cap
    rounds: [1, 2]
    status: open
    class: decision
    severity: LOW
    fix: design-wrong
  - key: battencli-package-doc-omits-hub-cap
    rounds: [1]
    status: resolved
  - key: view-doc-omits-hub-cap
    rounds: [1]
    status: resolved
  - key: overview-understates-hub-cap-scope
    rounds: [1]
    status: resolved
---
Round 1 raised the config category of `beam.hub_max_runs`, the done runs `HubSlots` counts, the stated overshoot bound,
missing test rows, error handling on a failed hub or owner read, stale docs, and the merge danger call.
Round 2 reports all of those resolved.

Two LOW keys stay open.
`hub-cap-placement-in-settings-table`: the parent ruled it in scope, and the review found the hub cap only on the line under the table.
Its class moved from `decision` to `scope` with that ruling.
`front-task-exempt-from-hub-cap`: the parent holds the ruling on whether an open front task may start past the hub cap.

Round 2 has no BLOCKING and no gating-class finding.
