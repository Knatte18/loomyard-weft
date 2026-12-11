---
dispositions:
  - id: F1
    disposition: fixed
---

## Changes

- F1: `internal/farmlisten/tentpeer_linux_test.go:98` now passes `unix.MSG_CMSG_CLOEXEC` instead of `0` to `unix.Recvmsg` in `dialFromTent`.
  Committed as `a77dc9d48`.
  `lym gate test --tier 1 ./internal/farmlisten -- -run TestSocket_TentedPeer -v` passed 9 and skipped none after the change.
  No assertion was added, changed or moved, so there was no red-check.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency: no findings.
  It noted a twin `Recvmsg` with flags `0` at `internal/creelengine/peer_linux_test.go:54`, outside F1's location and not raised as a finding, so I left it alone.
- fix-proposal: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
