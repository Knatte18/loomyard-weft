---
round: 1
ledger:
    - key: loomcli-stub-driver-waits-on-removed-color-line
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: shellguard-rows-file-length-ratchet
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: computed-rm-scan-misses-own-argument-expansions
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: persisted-color-reload-step-stale-pending
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: creel-peer-reaped-change-outside-board-entry
      rounds:
        - 1
      status: open
      class: decision
      severity: MEDIUM
      fix: mechanical
    - key: restart-unlanded-injection-test-loosened
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: old-color-inject-blocks-creel-queue
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: design-wrong
    - key: overview-describes-old-computed-rm-rule
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: merge-danger-blast-radius-too-narrow
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: paste-smoke-test-probes-with-color
      rounds:
        - 1
      status: open
      class: consistency
      severity: NIT
      fix: mechanical
---
First round, ten findings.
Two BLOCKING design findings (F1, F2) and three MEDIUM design findings (F3, F4, F6) gate the loop.
F5 awaits the parent's scope ruling.
