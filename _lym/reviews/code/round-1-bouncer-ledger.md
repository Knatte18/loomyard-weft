---
round: 1
ledger:
    - key: template-comment-short-config-key-name
      rounds:
        - 1
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: mechanical
    - key: doc-switch-back-to-direct-leaves-loopback-listener
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: merge-danger-door-two-way-despite-new-machine-key
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: gate-status-help-omits-forward-object
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: daemon-wakeups-list-omits-forward-loop
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: run-forward-wait-has-no-pipe-bound
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
---
Round 1 raised six findings on the SSH farm transport.

- The blocking one is the short-form config key name in the gate template comment.
- Two MEDIUM findings concern text: the doc's path from the ssh transport back to direct, and the door named under Merge danger.
- Three LOW findings concern the gate status help, the list of unbounded waits, and a missing wait delay on the ssh process.

The review found no defect in the setup script's widened key options, the port-collision path, the transport default, or the retry and give-up loop apart from the wait delay.
