---
round: 1
ledger:
  - key: reroot-line-names-unchanged-targets
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: marked-scope-rereads-targets-silently
    rounds: [1]
    status: open
    class: design
    severity: NIT
    fix: mechanical
---

Round 1 raised two non-gating findings, both about the stderr reporting of targets reread from the worktree root.

- `reroot-line-names-unchanged-targets` (F1): `withRerootedTargets` in `internal/gatecli/targetpath.go` renders every typed target in the line, including one that exists in the run dir and stays as typed.
- `marked-scope-rereads-targets-silently` (F2): `markedScope` in `internal/gatecli/only.go` rereads targets and prints no line.

The review rejected one scope finding about the reproduction running over tier0, which sets no `dir`.
