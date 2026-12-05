---
round: 2
ledger:
    - key: areaengine-missing-from-degrading-set
      rounds:
        - 1
      status: resolved
    - key: hub-layer-holds-area-setting-against-config-layers
      rounds:
        - 1
        - 2
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: mechanical
    - key: tests-skip-by-design-off-linux
      rounds:
        - 1
      status: resolved
    - key: unreadable-switch-fails-area-stop-and-registry
      rounds:
        - 1
      status: resolved
    - key: boot-refusal-without-area-file-untested
      rounds:
        - 1
      status: resolved
    - key: run-process-record-check-loosened
      rounds:
        - 1
      status: resolved
    - key: beam-start-does-not-boot-through-supervisor
      rounds:
        - 1
        - 2
      status: open
      class: decision
      severity: MEDIUM
      fix: design-wrong
    - key: existing-area-hubs-silently-lose-area
      rounds:
        - 1
        - 2
      status: open
      class: decision
      severity: MEDIUM
      fix: design-wrong
    - key: hubregistry-doc-describes-old-rule
      rounds:
        - 1
      status: resolved
    - key: merge-danger-understates-change
      rounds:
        - 1
      status: resolved
    - key: summary-says-switch-read-only-with-area-file
      rounds:
        - 1
      status: resolved
    - key: switch-read-error-names-no-way-forward
      rounds:
        - 1
      status: resolved
    - key: daemon-spawn-not-refused-switch-on-no-file
      rounds:
        - 1
      status: resolved
    - key: config-refused-over-stopped-area-hub
      rounds:
        - 1
        - 2
      status: open
      class: decision
      severity: LOW
      fix: design-wrong
    - key: stale-creelcli-test-comment
      rounds:
        - 1
      status: resolved
---
Round 2 resolved eleven of the round 1 keys.
Four stay open.
`hub-layer-holds-area-setting-against-config-layers` is round 2's F1: the pattern bullet still denies a hub layer area setting, and it blocks.
`beam-start-does-not-boot-through-supervisor` (F2), `existing-area-hubs-silently-lose-area` (F3) and
`config-refused-over-stopped-area-hub` (F4) await a parent ruling and are not gating.
