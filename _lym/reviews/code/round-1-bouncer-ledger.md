---
round: 1
ledger:
    - key: keep-off-refusal-sticks-to-connection
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: kept-off-row-runs-local-after-grant
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: one-failed-request-rules-peer-out
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: draining-listener-fails-no-local-run
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: auto-run-waits-for-down-peer
      rounds:
        - 1
      status: open
      class: scope
      severity: MEDIUM
      fix: mechanical
    - key: throttle-follows-hub-not-peer
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: peer-without-history-weighs-zero
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: peer-list-names-wrong-hubs-and-beams
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: further-farm-user-peers-never-get-row
      rounds:
        - 1
      status: open
      class: scope
      severity: MEDIUM
      fix: design-wrong
    - key: farm-docs-describe-old-placement
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: farm-setting-comments-promise-fallback
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: help-and-package-docs-contradict-placement
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: way-forward-names-one-of-two-entries
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: unreadable-local-pool-pins-kept-off-run
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: listener-start-failure-promises-local-run
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: leaser-calls-every-peer-chosen
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: keep-off-refusal-says-grants-access
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: status-readers-judge-first-peer-only
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: keep-off-asks-needless-root-step
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: one-peer-start-makes-all-expected
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
---
Round 1, the first pass, raised 20 findings and all are open.

The pure decisions, record, policy, verb and shell guard were reported sound. The faults are where a run or a connection outlives its first decision: after a lease grant, after a keep-off is removed, and when a listener or peer changes state during a wait. Further clusters are per-peer handling that still follows the first or chosen peer (throttle, pairing, status readers, expected state) and docs or comments that still describe the old placement and local fallback.
