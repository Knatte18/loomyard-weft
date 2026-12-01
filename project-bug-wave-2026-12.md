# P5 Bug and enhancement wave of 2026-12-01: notes bundled into darn tasks by package

Rendered 2026-12-01 15:06 UTC; every age below is as of then.
Under: [Board](README.md).

[`bug-wave-2026-12`](design-bug-wave-2026-12.md) · Age 4m · Owner `neve`

Groups the darn tasks bundled from the board's bug and enhancement notes on 2026-12-01, each bundle holding notes whose fixes touch the same packages (operator, 2026-12-01).

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Draft (6)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T10 | `draft` **Fixer and reviewer stencils close their red-check, throwaway-repository, records-git, merge-base and before-checkout gaps** | [`fixer-stencil-rules`](design-fixer-stencil-rules.md) | darn |  |  | 6h<br>0m | burler, stencil, process, webster |
| T13 | `draft` **Plan review checks cards against what governs them, and the plan fix loop escalates instead of spinning** | [`plan-review-loop`](design-plan-review-loop.md) | darn |  |  | 6h<br>0m | burler, stencil, loom, config |
| T15 | `draft` **Code-Bouncer escalations settle on one decision by the right decider, and a failed arbiter spawn is reported at once** | [`circling-decision-routes`](design-circling-decision-routes.md) | darn |  |  | 1d<br>0m | shed, stencil, loom, arbiter |
| T18 | `draft` **Webster report, record-batch and recover-batch accept what an agent writes and let a parent decision clear a failed batch** | [`webster-batch-recovery`](design-webster-batch-recovery.md) | darn |  |  | 6h<br>0m | webster |
| T19 | `draft` **Drift halts that need no human: renamed tests followed, slow capture child retried and reaped, amend admitted while Darn-Write is stuck** | [`drift-halt-fixes`](design-drift-halt-fixes.md) | darn |  |  | 6h<br>0m | drift, darn |
| T20 | `draft` **lym gate test selects one test of any tier, prints every finding and names memory holders** | [`gate-filter-report-fixes`](design-gate-filter-report-fixes.md) | darn |  |  | 6h<br>0m | gate, dotnet |
