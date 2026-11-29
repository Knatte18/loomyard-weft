---
round: 1
ledger:
  - key: bootstrap-token-clear-unverified-root-binary
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: first-server-binary-no-probe-retry-link
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: second-server-instance-sweeps-live-runs
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: local-rerun-holds-farm-lease-stale-baseline
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: runner-tmpdir-not-lymtemp
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: wsl2-leak-bounds-unprobed
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: runner-env-overridden-by-shared-attempt-code
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: caller-runner-render-count-split-undecided
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: build-id-undefined
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: pending-update-grants-and-two-callers
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: probe-undefined-swap-no-fallback
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: local-queue-inputs-missing-from-wait-records
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: detached-front-per-host-figure
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: design-wrong
  - key: ramfs-size-unpinned-busy-without-trim
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: apt-install-no-update-noninteractive
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: pair-before-opt-in-no-listener
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: handshake-and-frames-not-role-bound
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: cross-pairing-isolation-unbounded
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: root-steps-untestable-at-named-tier
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: runner-state-inside-git-tree
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: farm-prebuilt-lym-identity-differs
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: escaped-processes-outlive-runner
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: missing-module-zip-false-red
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: namespace-mechanism-and-septim-premise
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: bound-cross-references-wrong
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: tier-slots-above-farm-count
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: design-wrong
  - key: global-excludes-not-sent
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: gotoolchain-not-set
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: shared-build-step-host-undecided
    rounds: [1]
    status: open
    class: scope
    severity: LOW
    fix: design-wrong
  - key: support-log-token-claim-mismatch
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: runner-spawn-line-logs-test-targets
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: gate-farm-pattern-text-narrower-than-decisions
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: local-hostname-resolution-unpinned
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: listen-port-choice-unstated
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
---

Round 1 is the first round, and every finding in it is open.

The BLOCKING group is about trust and safety of the farm server (bootstrap, first binary, single instance, WSL2 bounds)
and about two rule breaks against existing code (the local rerun's slot lease, the runner's `TMPDIR`).

The MEDIUM group clusters in the split between caller and runner (environment, rendering and counting, binary identity, tree layout, process cleanup),
the update path (build id, probe, pending update),
and premises the record has not pinned (RAM root size, namespace mechanism, testability of root steps).
