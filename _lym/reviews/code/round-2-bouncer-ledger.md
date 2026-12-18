---
round: 2
ledger:
  - key: login-installs-unverified-plugin-tar
    rounds: [1]
    status: resolved
  - key: failed-install-strands-farm-and-demotes-peer
    rounds: [1]
    status: resolved
  - key: no-pending-record-covers-install
    rounds: [1]
    status: resolved
  - key: first-release-falls-back-to-link-push
    rounds: [1, 2]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: gate-farm-forced-command-clause-stale
    rounds: [1]
    status: resolved
  - key: farmserve-doc-names-old-forced-command
    rounds: [1]
    status: resolved
  - key: start-error-counts-as-failed-check
    rounds: [1]
    status: resolved
  - key: interrupted-swap-back-misreported
    rounds: [1]
    status: resolved
  - key: failed-record-write-failure-only-warns
    rounds: [1]
    status: resolved
  - key: payload-write-error-lost
    rounds: [1]
    status: resolved
  - key: early-return-leaves-farm-marked-down
    rounds: [1]
    status: resolved
  - key: lacking-cause-names-wrong-serial
    rounds: [1]
    status: resolved
  - key: deploy-lock-ignores-listener-context
    rounds: [1]
    status: resolved
  - key: test-start-hangs-cleanup
    rounds: [1]
    status: resolved
  - key: login-subtests-not-parallel
    rounds: [1]
    status: resolved
---
Round 1 raised 15 findings. Round 2 resolved 14 of them, some fixed differently from what round 1 proposed. The one still open is the first-release link-push fallback, a `decision` finding held by the parent. The ruling arbiter-r1-73d2f5 chose to keep the link push, and round 2 found its premises hold in the code. Round 2 raised no new finding, so the loop has converged.
