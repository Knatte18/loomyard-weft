---
round: 2
ledger:
  - key: panic-halt-lifted-by-runs-own-loop-write
    rounds: [1]
    status: resolved
  - key: failed-panic-reexec-never-retried
    rounds: [1]
    status: resolved
  - key: shared-package-pass-goroutines-unwrapped
    rounds: [1]
    status: resolved
  - key: no-test-for-goroutine-panic-in-inprocess-pass
    rounds: [1, 2]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: failed-panic-reexec-disables-replaced-binary-hold
    rounds: [1]
    status: resolved
  - key: goroutine-panic-racing-or-after-pass-end-owes-nothing
    rounds: [1]
    status: resolved
  - key: failed-mark-write-loses-halt
    rounds: [1]
    status: resolved
  - key: no-scan-refuses-new-bare-go-in-pass-code
    rounds: [1]
    status: resolved
  - key: spawn-doc-names-one-pass-hold
    rounds: [1]
    status: resolved
  - key: startready-doc-names-one-pass-hold
    rounds: [1]
    status: resolved
  - key: package-doc-omits-panic-halt-and-reexec
    rounds: [1]
    status: resolved
---

Round 1 approved the diff with no BLOCKING finding and left open concerns on panic-halt durability, re-exec recovery, goroutine coverage, a test seam, an enforcement scan and doc comments.

Round 2 reports all of these resolved except the test of the panicked-pass path in `RunPassInProcess`.
The parent ruled that test in scope, and the fixer gave it no disposition.
The review spells out the seam and the test rows, so the fix is marked mechanical.

The round-2 review also notes, without filing a finding, a narrow window in which a keeper spawned by the panicked pass has not yet taken the run's loop lock and reads as no loop.
It rates this below the round's BLOCKING bar.
