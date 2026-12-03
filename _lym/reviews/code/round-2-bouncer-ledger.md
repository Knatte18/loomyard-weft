---
round: 2
ledger:
    - key: seed-child-removes-local-overrides
      rounds:
        - 1
        - 2
      status: resolved
      class: scope
      severity: BLOCKING
      fix: design-wrong
    - key: hubreconcile-restore-removes-concurrent-override
      rounds:
        - 1
      status: resolved
    - key: drift-resume-window-restart-unreachable
      rounds:
        - 1
        - 2
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: gate-front-plain-worktree-outside-hub
      rounds:
        - 1
      status: resolved
    - key: report-landed-speedup-unmeasured
      rounds:
        - 1
        - 2
      status: open
      class: decision
      severity: MEDIUM
      fix: mechanical
    - key: kept-ask-exemption-reason-inaccurate
      rounds:
        - 1
        - 2
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: merge-danger-blast-radius-too-narrow
      rounds:
        - 1
      status: resolved
---
Round 1 opened every key.
Round 2 resolved the hub reconcile restore, the gate front's plain-worktree resolution and the blast radius.

- The local-override ask (#378) stays open on the Seed-Child path:
  the fix narrowed the removals, but a named module's whole local file is still replaced,
  and the change description claims more than that.
- The drift window (#379 area) stays open: the round 1 fix did not reach the re-step over a kept snapshot,
  where a guard halt records no end time.
- The `report landed` speedup still has no before or after figure, and no added decision entry rules on it;
  the run's parent decides between measuring and stating that it was not measured.
- The kept-ask comment still overstates when the live reports are rewritten.
