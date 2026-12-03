---
round: 1
ledger:
  - key: seed-child-removes-local-overrides
    rounds: [1]
    status: open
    class: scope
    severity: BLOCKING
    fix: design-wrong
  - key: hubreconcile-restore-removes-concurrent-override
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: drift-resume-window-restart-unreachable
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: gate-front-plain-worktree-outside-hub
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: report-landed-speedup-unmeasured
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: mechanical
  - key: kept-ask-exemption-reason-inaccurate
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: merge-danger-blast-radius-too-narrow
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 opened every key above.

- The local-override ask (#378) has two open sides: the Seed-Child path that overwrites and removes local files,
  and hub reconcile's failed-commit restore, which can still remove an override written during the walk.
  Which of them removed the override in the reported run is unproven.
- The drift resume change does not reach the path of the reported second halt.
- `lym gate test` resolves a plain worktree's hub in the runner but not in the detached front.
- The `report landed` speedup has no before or after timing; the run's parent decides between measuring and dropping the claim.
- The kept-ask exemption's stated reason and the change description's blast radius are inaccurate.
