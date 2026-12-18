---
round: 2
ledger:
  - key: extensionless-remap-only-in-cardpackages
    rounds: [1]
    status: resolved
  - key: extensionless-file-removed-later-in-gated-set
    rounds: [1, 2]
    status: open
    class: decision
    severity: LOW
    fix: design-wrong
---

Round 1 raised two findings, and round 2 raised none that is new.

- `extensionless-remap-only-in-cardpackages` (round 1 F1): resolved.
  Round 2 reports that `CardTargetDirs` now maps a non-member file target to its parent directory and that every consumer passes a file check.
- `extensionless-file-removed-later-in-gated-set` (F2): still open at LOW.
  An extensionless file that an earlier card writes and a later card removes still reaches `go test`.
  The review says the parent and the arbiter both ruled to accept the gap, with a follow-up filed as a board note, and that no `Added after Discussion` entry settles it.

The loop converged at round 2.
