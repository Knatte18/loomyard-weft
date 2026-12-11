---
round: 1
ledger:
  - key: down-listing-error-misreads-exiting-server
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: server-lock-test-stops-short-of-spawn
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
---

Round 1 opened two keys. There was no earlier ledger.

- `down-listing-error-misreads-exiting-server` (F1): Down's new listing rule in `endSessionAndEmptyServerLocked` treats any listing error that `IsNoServer` does not match as "server still up".
  That misses a tmux that exits after Down kills the last session (`server exited unexpectedly`, `lost server`), and it misses every case on Windows.
  The proposed fix decides from the process table (`serverProcessesOnSocket`) through a new test seam, and it changes the docs that state the rule.
  The rule itself changes, so the fix is design-wrong and needs a fresh review.
- `server-lock-test-stops-short-of-spawn` (F2): `TestEnsureServerAndSession_HoldsTheServerLockWhileItChecksForItsSession` never runs the spawn through the fake tmux.
  The fix sets `e.toldTmux`, scripts `new-session`, asserts that it runs under the lock, and renames the test.
  The finding text spells out the local correction, so it is mechanical.
