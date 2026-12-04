---
round: 1
ledger:
  - key: preverify-fixer-on-batch-landed-run
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: overview-finalize-paragraph-stale-on-preverify
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: preverify-task-head-check-untested
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: landingshed-doc-contradicts-preverify
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: slotsflag-doc-not-pinned-across-builds
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: preverified-first-pass-waits-for-batch
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: preverify-uses-task-worktree-not-scratch-tree
    rounds: [1]
    status: open
    class: decision
    severity: LOW
    fix: design-wrong
---

Round 1 opened every key.
The gating ones concern the new pre-verify in `internal/landingshed`:
its fixer can run on a run another holder's batch has landed meanwhile,
and no test moves the task head between a passed pre-verify and the locked pass.
The other keys are stale landing prose in `docs/overview.md` and the package doc, the `SlotsFlag` doc comment,
a batch wait on a run that leads no batch, and a choice of merge tree left for the parent to rule.
