---
round: 2
ledger:
  - key: kept-description-duplicates-committed-summary
    rounds: [1]
    status: resolved
  - key: orch-role-contradicts-empty-landing-line
    rounds: [1]
    status: resolved
  - key: study-report-not-landed-as-file
    rounds: [1, 2]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: class-docs-omit-empty-landing-line
    rounds: [1]
    status: resolved
---
Round 1's BLOCKING finding on the Finalize copy into `_lym/kept/description.md` is resolved:
the copy is gone, and the empty landing's notice names the committed `_lym/landing/summary.md` and the restoring verb.
The orch-role wording and the class-doc enumerations are resolved in round 2.
The study-report gap was ruled accepted by the arbiter;
what stays open is the change description's `darn.report_dir` bullet, which must say the docs profile sets no `report_dir`,
that this change only makes such a run's empty landing reported, and that landing a study report as a file is a follow-up.
That is a text correction to the change description, not gating, so the loop converges at round 2.
