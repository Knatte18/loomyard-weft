---
round: 1
ledger:
    - key: kept-build-git-leads-server-to-operator-files
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: live-run-redirects-server-work-in-reused-dirs
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: own-user-reexec-misses-inherited-child-reap
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: ram-root-not-mounted-over-host-tmpfs
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: unrecorded-current-release-refuses-runs
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: one-unusable-peer-dir-stops-every-trim
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: gate-farm-guide-shared-caches-layout
      rounds:
        - 1
      status: open
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: own-key-hello-names-no-pin-machine
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: release-refusals-lack-way-forward
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: trust-change-does-not-reach-connected-caller
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: own-user-messages-name-farm-user-steps
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: comments-describe-old-shared-cache-layout
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: run-dir-name-can-collide-with-shared-cache
      rounds:
        - 1
      status: open
      class: design
      severity: NIT
      fix: mechanical
    - key: server-early-exit-formats-nil-error
      rounds:
        - 1
      status: open
      class: consistency
      severity: NIT
      fix: mechanical
---
Round 1 is the first round, with 14 findings, all open.

The review reports that every part of D6 is built and that the confinement of a run's own processes holds. The gap it names is in the server, which works with the operator's rights on files a run has written. The two BLOCKING findings on that gap were found by reading and were not driven. The third BLOCKING finding is a listed-constraint violation with no observed effect.
