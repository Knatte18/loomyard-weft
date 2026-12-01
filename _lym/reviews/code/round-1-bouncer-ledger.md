---
round: 1
ledger:
  - key: reinterpret-flags-contradict-worktree-rename
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: waiting-prime-set-key-no-test
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: missing-root-cause-trailer
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: refused-lines-mailed-every-walk
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
---

Round 1 raised four findings, all open.
F2 (`waiting-prime-set-key-no-test`) is the only gating one.
The other three are a contradicting notice on a worktree-file rename, a missing `Root-Cause:` trailer, and refused-value lines mailed on every walk while a key waits.
Each fix is a local correction its finding text already fixes.
