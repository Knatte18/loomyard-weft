---
round: 1
ledger:
    - key: hub-max-runs-config-category
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: hubslots-counts-done-runs
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: overshoot-bound-statement-false
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: merge-danger-understated
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: hub-read-startready-test-rows-missing
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: hub-cap-side-behaviour-test-rows-missing
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: failed-hub-read-blanks-dobby-view
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: design-wrong
    - key: failed-hub-read-skips-rest-of-tick
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: design-wrong
    - key: unresolved-owner-fails-hub-count
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: hub-cap-placement-in-settings-table
      rounds:
        - 1
      status: open
      class: decision
      severity: LOW
      fix: design-wrong
    - key: front-task-exempt-from-hub-cap
      rounds:
        - 1
      status: open
      class: decision
      severity: LOW
      fix: design-wrong
    - key: battencli-package-doc-omits-hub-cap
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: view-doc-omits-hub-cap
      rounds:
        - 1
      status: open
      class: consistency
      severity: NIT
      fix: mechanical
    - key: overview-understates-hub-cap-scope
      rounds:
        - 1
      status: open
      class: consistency
      severity: NIT
      fix: mechanical
---
Round 1 is the first round, so every key is new and open.

The gating keys are the config category of `beam.hub_max_runs`, the done runs `HubSlots` counts,
the overshoot bound the docs state, and the untested hub read behaviour in `startReady`.
The remaining keys cover the change description's merge danger, error handling on a failed hub or owner read,
further missing test rows, and stale or incomplete documentation.
The two `decision` keys, hub cap placement and the front-task exemption, await the run's parent.
