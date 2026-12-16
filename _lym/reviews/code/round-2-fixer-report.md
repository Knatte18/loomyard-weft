---
dispositions:
  - id: F2
    disposition: fixed
---

# Fixer report, code review round 2

## Changes

- **F2** (`f18b5b663`, header in `4e978e0d0`):
  - `internal/gitexec/hostgate.go` has two exported test seams, `SetHostGate` and `SetHostProbe`;
    `SetHostGateForTest` and `SetHostProbeForTest` wrap them.
  - `cmd/lym/testonlycode_linux_test.go` allows both seams.
  - The pause-gate test in `internal/gitrepo/remoterefslock_integration_test.go` now also pins the host-wait order.
    It is renamed to `TestHoldRemoteRefs_PassesTheHostWaitAndPauseGateBeforeTheLockAndSleepsNeitherUnderIt`,
    and the file header names the new checks.
  - The origin URL is a `github.com` one, and the hermetic git environment refuses its https transport, so no call reaches the network.
  - Red-check with `AwaitRemoteHost` removed: the test failed with "host wait slept before the lock = 0s; want 2m".
  - Red-check with `HoldHostWaitsUnslept` removed: the test failed.
    The held lock was taken during each of the fetch's sleeps, the fetch ran git and returned no `HostWait` error,
    and it slept 4 times under the lock.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency, LOW, stale file header of the lock test: fixed (`4e978e0d0`).
- fix-proposal, LOW, the same stale header: fixed, merged with the finding above.

## Disputed

None.

## Deferred

None.

## Rulings

None.
