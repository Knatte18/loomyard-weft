---
round: 1
ledger:
  - key: restore-label-claims-no-rerun
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: restore-label-host-local-for-local-run
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
---

Round 1 raised two LOW design findings on the restore-failure closing label in `gatecli`.
F1 maps to `restore-label-claims-no-rerun`: the label says the run was not rerun although a rerun can reach it.
F2 maps to `restore-label-host-local-for-local-run`: the label offers `--host local` for a run that already ran locally.
Both fixes are local and fixed by the finding text.
