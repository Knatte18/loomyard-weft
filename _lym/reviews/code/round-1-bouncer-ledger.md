---
round: 1
ledger:
  - key: uses-read-contradicts-one-read-round
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: fslink-allowlist-out-of-scope-conflicts-main
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
  - key: package-and-uses-file-reads-not-followable
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
---

Round 1 raised three findings, none gating.
The on-demand `Uses:` read conflicts with the one-read-message round rule (F1).
The `account-dir-trials/` allowlist commit is outside the board entry and conflicts with main in the fslink test (F2).
The bound names no followable read for package targets and file-shaped `Uses:` entries (F3).
F1 and F3 share one sentence in both stencils and are fixed as one rewrite.
