---
round: 3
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
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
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
    rounds: [2, 3]
    status: open
    class: design
    severity: LOW
    fix: mechanical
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
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: listener-bound-to-hostname-is-loopback
    rounds: [3]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
  - key: stand-ins-lack-recording-and-contract-test
    rounds: [3]
    status: open
    class: design
    severity: BLOCKING
    fix: design-wrong
---

Round 3 resolved five of the keys open after round 2:
the caller and runner split, the local queue's wait records, the `/proc` mount propagation, the GOROOT symlinks and the second RAM-root mount.

Still open from earlier rounds:

- `wsl2-leak-bounds-unprobed` (F43): D11 isolates by listed paths and a network namespace.
  Host daemon sockets under `/run`, AF_VSOCK and writable submounts stay open.
  Each round so far closed the instances named and left the bound false.
- `shortcut-target-exceeds-windows-limit` (F47): the target fits, but its tier0 criterion forbids a pairing field the fixed target holds.
- `runner-spawn-line-logs-test-targets` (F48): D11 claims no tree paths or test names are logged, but changes only the spawn lines.

New in round 3:

- `wslinterop-probe-may-refuse-every-start` (F44): D9's binfmt refusal is not pinned against D19's interop setting.
- `listener-bound-to-hostname-is-loopback` (F45): D6 binds the host name, which resolves to a loopback address on Neve.
- `stand-ins-lack-recording-and-contract-test` (F46): the apt-get and injected `/proc` stand-ins name neither.
