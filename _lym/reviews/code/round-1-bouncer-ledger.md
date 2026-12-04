---
round: 1
ledger:
  - key: farm-no-package-tool-skips-git-tmux-floor
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
---

Round 1 raised one finding (F1).
A non-root farm with no package tool reports ready even when its git or tmux is below lym's floor,
because that branch of `machine.provision` in `internal/farmserve/provision.go` returns before the floor check.
The finding text fixes the result: call the floor check in that branch and refuse when it names a tool.
