---
round: 3
ledger:
    - key: farm-build-cache-not-shared
      rounds:
        - 1
      status: resolved
    - key: farm-command-env-contradiction
      rounds:
        - 1
      status: resolved
    - key: kill-path-misses-command-process-groups
      rounds:
        - 1
        - 2
      status: resolved
    - key: overdue-runner-row-reaches-no-kill
      rounds:
        - 1
      status: resolved
    - key: runner-tests-bypass-startfarm
      rounds:
        - 1
      status: resolved
    - key: tier0-deadline-row-waits-production-grace
      rounds:
        - 1
      status: resolved
    - key: gatecli-package-doc-stale
      rounds:
        - 1
      status: resolved
    - key: farm-mux-receiver-blocks-connection
      rounds:
        - 1
      status: resolved
    - key: tier-memory-cap-not-sent
      rounds:
        - 1
      status: resolved
    - key: farm-lease-missing-release
      rounds:
        - 1
      status: resolved
    - key: farm-built-stamp-unreadable-in-parity-test
      rounds:
        - 1
      status: resolved
    - key: caller-deadline-counts-setup-and-cut-prebuild
      rounds:
        - 1
      status: resolved
    - key: pair-ends-live-listener-without-drain
      rounds:
        - 1
      status: resolved
    - key: granted-unstarted-lease-escapes-drain
      rounds:
        - 1
      status: resolved
    - key: nested-slot-inheritance-unreachable-on-farm
      rounds:
        - 1
      status: resolved
    - key: tar-unpack-writes-through-symlink
      rounds:
        - 1
        - 2
      status: resolved
    - key: dial-loop-spawns-nothing-text-stale
      rounds:
        - 1
      status: resolved
    - key: runner-test-missing-linux-suffix
      rounds:
        - 1
      status: resolved
    - key: drain-row-refusal-unreachable-via-gate-call
      rounds:
        - 1
      status: resolved
    - key: farm-path-drops-env-override-and-trimpath-lines
      rounds:
        - 1
      status: resolved
    - key: longwait-reads-farm-records-unstated
      rounds:
        - 1
      status: resolved
    - key: run-ending-before-runner-start-unstated
      rounds:
        - 2
      status: resolved
    - key: farm-without-go-records-red-tier
      rounds:
        - 2
      status: resolved
    - key: test-farm-server-never-gets-ram-root
      rounds:
        - 2
      status: resolved
    - key: refused-remount-row-sweeps-own-setup
      rounds:
        - 2
      status: resolved
    - key: socket-test-timing-closes-farm-connection
      rounds:
        - 2
      status: resolved
    - key: runner-grace-rows-assert-real-time-bound
      rounds:
        - 2
        - 3
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: mechanical
    - key: memory-capped-tiers-excluded-against-d16
      rounds:
        - 2
      status: resolved
    - key: build-identity-criterion-untested
      rounds:
        - 2
      status: resolved
    - key: tree-upload-leaves-drain-unbounded
      rounds:
        - 3
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: drain-loop-never-backs-off
      rounds:
        - 3
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: design-wrong
---
Round 3 leaves one earlier defect open: runner test rows in card 7 that still depend on a few real seconds.
The `dialer.serve` row and the result-expecting rows under the same timeout and grace remain,
while the cancel row is sound.

Two keys are new, both on the farm listener's drain in card 9:
a run still uploading its tree holds the drain with no bound, against D4,
and the drain loop never backs off, against the decision record's Constraint on long-lived loops.

The memory-capped tier question is settled by an added decision-record entry of 2026-11-30,
and the tar unpack defect is closed.
