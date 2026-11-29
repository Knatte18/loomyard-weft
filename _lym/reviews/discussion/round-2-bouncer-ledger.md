---
round: 2
ledger:
  - key: bootstrap-token-clear-unverified-root-binary
    rounds: [1]
    status: resolved
  - key: first-server-binary-no-probe-retry-link
    rounds: [1]
    status: resolved
  - key: second-server-instance-sweeps-live-runs
    rounds: [1]
    status: resolved
  - key: local-rerun-holds-farm-lease-stale-baseline
    rounds: [1]
    status: resolved
  - key: runner-tmpdir-not-lymtemp
    rounds: [1]
    status: resolved
  - key: wsl2-leak-bounds-unprobed
    rounds: [1, 2]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: runner-env-overridden-by-shared-attempt-code
    rounds: [1]
    status: resolved
  - key: caller-runner-render-count-split-undecided
    rounds: [1, 2]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: build-id-undefined
    rounds: [1]
    status: resolved
  - key: pending-update-grants-and-two-callers
    rounds: [1]
    status: resolved
  - key: probe-undefined-swap-no-fallback
    rounds: [1]
    status: resolved
  - key: local-queue-inputs-missing-from-wait-records
    rounds: [1, 2]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: detached-front-per-host-figure
    rounds: [1]
    status: resolved
  - key: ramfs-size-unpinned-busy-without-trim
    rounds: [1]
    status: resolved
  - key: apt-install-no-update-noninteractive
    rounds: [1]
    status: resolved
  - key: pair-before-opt-in-no-listener
    rounds: [1]
    status: resolved
  - key: handshake-and-frames-not-role-bound
    rounds: [1]
    status: resolved
  - key: cross-pairing-isolation-unbounded
    rounds: [1]
    status: resolved
  - key: root-steps-untestable-at-named-tier
    rounds: [1]
    status: resolved
  - key: runner-state-inside-git-tree
    rounds: [1]
    status: resolved
  - key: farm-prebuilt-lym-identity-differs
    rounds: [1]
    status: resolved
  - key: escaped-processes-outlive-runner
    rounds: [1]
    status: resolved
  - key: missing-module-zip-false-red
    rounds: [1]
    status: resolved
  - key: namespace-mechanism-and-septim-premise
    rounds: [1]
    status: resolved
  - key: bound-cross-references-wrong
    rounds: [1]
    status: resolved
  - key: tier-slots-above-farm-count
    rounds: [1]
    status: resolved
  - key: global-excludes-not-sent
    rounds: [1]
    status: resolved
  - key: gotoolchain-not-set
    rounds: [1]
    status: resolved
  - key: shared-build-step-host-undecided
    rounds: [1]
    status: resolved
  - key: support-log-token-claim-mismatch
    rounds: [1]
    status: resolved
  - key: runner-spawn-line-logs-test-targets
    rounds: [1, 2]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: gate-farm-pattern-text-narrower-than-decisions
    rounds: [1]
    status: resolved
  - key: local-hostname-resolution-unpinned
    rounds: [1]
    status: resolved
  - key: listen-port-choice-unstated
    rounds: [1]
    status: resolved
  - key: shortcut-target-exceeds-windows-limit
    rounds: [2]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: runner-proc-mount-propagates-to-server
    rounds: [2]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: goroot-symlinks-sent-dangling
    rounds: [2]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: ram-root-second-mount-stacks
    rounds: [2]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
---

Round 2 resolved most of round 1's keys.

Four round-1 keys are still open:

- `wsl2-leak-bounds-unprobed`: filesystem unix sockets reach Windows despite the loopback-only network namespace.
- `caller-runner-render-count-split-undecided`: caller-side checks read farm dirs, and the guard settings are not sent.
- `local-queue-inputs-missing-from-wait-records`: `PriorityOther` waiters hold no ticket, and `Holder` lacks the gate key.
- `runner-spawn-line-logs-test-targets`: the prebuild spawn line still logs tree paths.

The new keys are all BLOCKING and concern the farm server on its real host:
the bootstrap's shortcut length, mount propagation, the sent toolchain and the RAM root across restarts.
