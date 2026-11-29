---
round: 4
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
    rounds: [1, 2, 3]
    status: resolved
  - key: runner-env-overridden-by-shared-attempt-code
    rounds: [1]
    status: resolved
  - key: caller-runner-render-count-split-undecided
    rounds: [1, 2]
    status: resolved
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
    status: resolved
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
    rounds: [1, 2, 3]
    status: resolved
  - key: gate-farm-pattern-text-narrower-than-decisions
    rounds: [1, 4]
    status: open
    class: consistency
    severity: BLOCKING
    fix: mechanical
  - key: local-hostname-resolution-unpinned
    rounds: [1]
    status: resolved
  - key: listen-port-choice-unstated
    rounds: [1]
    status: resolved
  - key: shortcut-target-exceeds-windows-limit
    rounds: [2, 3]
    status: resolved
  - key: runner-proc-mount-propagates-to-server
    rounds: [2]
    status: resolved
  - key: goroot-symlinks-sent-dangling
    rounds: [2]
    status: resolved
  - key: ram-root-second-mount-stacks
    rounds: [2]
    status: resolved
  - key: wslinterop-probe-may-refuse-every-start
    rounds: [3]
    status: resolved
  - key: listener-bound-to-hostname-is-loopback
    rounds: [3]
    status: resolved
  - key: stand-ins-lack-recording-and-contract-test
    rounds: [3, 4]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: remount-pass-fails-on-hidden-mounts
    rounds: [4]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: core-dump-limit-lowerable-by-run
    rounds: [4]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
---

Round 4 resolved the isolation bounds, the binfmt probe, the listener bind, the shortcut target and the spawn-line logging.

Open after round 4:

- `stand-ins-lack-recording-and-contract-test` (F52, carries F46):
  the recordings and contract test are now named, but the plan cannot be carried out.
  The mount contract test cannot match differing hosts, nobody records the root apt-get answers,
  a recorded mount table cannot name a test-chosen RAM root, and the WSL recordings have no command or place.
- `gate-farm-pattern-text-narrower-than-decisions` (F51, reopened):
  the declared closed list omits values the decisions send.
- `remount-pass-fails-on-hidden-mounts` (F49, new):
  D11's remount pass selects mounts hidden under the fresh `/proc`, so the server never starts on such a host.
- `core-dump-limit-lowerable-by-run` (F50, new):
  D11's Bound says core dumps are closed, but a process may lower `RLIMIT_CORE` to 0.
