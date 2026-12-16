---
round: 1
ledger:
  - key: package-doc-overstates-bashrc-skip
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 raised one finding, F1. The package doc in `tenting.go` and the first doc line of `innerShellEnv` say no bash reads `~/.bashrc` under `SHLVL=1`. That holds only for a non-interactive bash on a socket. The fix changes comments only, and the review text gives the exact wording.
