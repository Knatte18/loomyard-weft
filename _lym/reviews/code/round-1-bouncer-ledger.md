---
round: 1
ledger:
    - key: cross-hub-request-skips-creel-trust
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: caller-placed-only-in-cwd-hub
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: no-pane-process-may-name-any-strand
      rounds:
        - 1
      status: open
      class: scope
      severity: MEDIUM
      fix: mechanical
    - key: repeat-call-queues-second-command
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: design-wrong
    - key: self-request-never-reports-connected
      rounds:
        - 1
      status: open
      class: scope
      severity: LOW
      fix: mechanical
    - key: inject-command-doc-names-only-orch
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: empty-strand-flag-takes-click-path
      rounds:
        - 1
      status: open
      class: design
      severity: NIT
      fix: mechanical
---
Round 1 opened every key.
The gating ones concern who may use `rc-on --strand`: cross-hub trust and the placement of the calling strand.
