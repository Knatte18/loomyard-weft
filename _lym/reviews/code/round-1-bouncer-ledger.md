---
round: 1
ledger:
    - key: orch-renew-resumes-launch-time-session
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: failed-relaunch-leaves-account-record-moved
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: dead-orch-resumes-on-unchecked-recorded-account
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: move-relaunch-races-watcher-restart
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: local-layer-beam-account-wins-over-account-set
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: detached-move-and-renew-wiring-untested
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: account-set-in-beam-untested
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: merge-danger-understates-door-and-radius
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: failed-renewal-reports-already-running
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: move-start-error-omits-written-task-account
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: startorch-doc-comment-stale
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: account-set-help-says-ran-under
      rounds:
        - 1
      status: open
      class: consistency
      severity: NIT
      fix: mechanical
    - key: always-renewal-records-pick-without-launch
      rounds:
        - 1
      status: open
      class: design
      severity: NIT
      fix: mechanical
---
Round 1 is the first round, and every key is open.
The gating weight sits on the orch relaunch path: which session it resumes, what a failed relaunch leaves in the run's account record,
whether a dead orch is checked, and how the relaunch interacts with the watcher's own restart.
The other gating keys are the `account set` write losing to a local-layer value, and missing tests for the detached move, the renew wiring and the beam case.
