---
round: 1
ledger:
    - key: unwaited-finished-sessions-unrecorded
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: resume-without-run-dir-loses-first-start
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: unpriced-warning-wrong-advice
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: overview-omits-unpriced-warning
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: description-omits-hours-gap
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: description-blast-radius-narrow
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
---
Round 1 found the prices, the cost-report warning and the resume path through a kept run directory correct.

Two gating gaps are open.
Sessions that are started and polled but never waited on (recover-batch, fix-verify, fix-plan and other users of `gatefixer.Await`) add no usage record and no span when they succeed.
A sampler or PR-Review resume with no earlier run directory replaces the recorded first start with a later one.

The four LOW findings concern the warning's wording, `docs/overview.md` and the change description in `_lym/landing/summary.md`.
