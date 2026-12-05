---
round: 1
ledger:
    - key: areaengine-missing-from-degrading-set
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: hub-layer-holds-area-setting-against-config-layers
      rounds:
        - 1
      status: open
      class: decision
      severity: BLOCKING
      fix: design-wrong
    - key: tests-skip-by-design-off-linux
      rounds:
        - 1
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: mechanical
    - key: unreadable-switch-fails-area-stop-and-registry
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: boot-refusal-without-area-file-untested
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: run-process-record-check-loosened
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: beam-start-does-not-boot-through-supervisor
      rounds:
        - 1
      status: open
      class: decision
      severity: MEDIUM
      fix: design-wrong
    - key: existing-area-hubs-silently-lose-area
      rounds:
        - 1
      status: open
      class: decision
      severity: MEDIUM
      fix: design-wrong
    - key: hubregistry-doc-describes-old-rule
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: merge-danger-understates-change
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: summary-says-switch-read-only-with-area-file
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: switch-read-error-names-no-way-forward
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: daemon-spawn-not-refused-switch-on-no-file
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: config-refused-over-stopped-area-hub
      rounds:
        - 1
      status: open
      class: decision
      severity: LOW
      fix: design-wrong
    - key: stale-creelcli-test-comment
      rounds:
        - 1
      status: open
      class: consistency
      severity: NIT
      fix: mechanical
---
Round 1 is the first round, so no earlier ledger exists.
Key to finding: F1 areaengine-missing-from-degrading-set, F2 hub-layer-holds-area-setting-against-config-layers,
F3 tests-skip-by-design-off-linux, F4 unreadable-switch-fails-area-stop-and-registry,
F5 boot-refusal-without-area-file-untested, F6 run-process-record-check-loosened,
F7 beam-start-does-not-boot-through-supervisor, F8 existing-area-hubs-silently-lose-area,
F9 hubregistry-doc-describes-old-rule, F10 merge-danger-understates-change,
F11 summary-says-switch-read-only-with-area-file, F12 switch-read-error-names-no-way-forward,
F13 daemon-spawn-not-refused-switch-on-no-file, F14 config-refused-over-stopped-area-hub,
F15 stale-creelcli-test-comment.
F2, F7, F8 and F14 await a parent ruling; the rest carry a fix the finding text already fixes.
