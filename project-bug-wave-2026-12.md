# P5 Bug and enhancement wave of 2026-12-01: notes bundled into darn tasks by package

Rendered 2026-12-01 17:52 UTC; every age below is as of then.
Under: [Board](README.md).

[`bug-wave-2026-12`](design-bug-wave-2026-12.md) · Age 2h · Owner `neve`

Groups the darn tasks bundled from the board's bug and enhancement notes on 2026-12-01, each bundle holding notes whose fixes touch the same packages (operator, 2026-12-01).

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (1)

| # | Task | Slug | Recipe | At | Owner | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T15 | **Code-Bouncer escalations settle on one decision by the right decider, and a failed arbiter spawn is reported at once** | [`circling-decision-routes`](design-circling-decision-routes.md) | darn | starting · Worktree-Create | neve | 1d<br>2h | shed, stencil, loom, arbiter |

## Ready (2)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T18 | **Webster report, record-batch and recover-batch accept what an agent writes and let a parent decision clear a failed batch** | [`webster-batch-recovery`](design-webster-batch-recovery.md) | darn |  | 1 | 9h<br>2h | webster |
| T19 | **Drift halts that need no human: renamed tests followed, slow capture child retried and reaped, amend admitted while Darn-Write is stuck** | [`drift-halt-fixes`](design-drift-halt-fixes.md) | darn |  | 2 | 9h<br>2h | drift, darn |

## Layer A (2)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T13 | **Plan review checks cards against what governs them, and the plan fix loop escalates instead of spinning** | [`plan-review-loop`](design-plan-review-loop.md) | darn | T15 |  | 9h<br>2h | burler, stencil, loom, config |
| T21 | **Config reconcile reports and migrates stale or misplaced beam values, and the board drops a moved key only once the prime holds it** | [`beam-config-migrate`](design-beam-config-migrate.md) | darn | T24 |  | 1d<br>2h | config, reconcile, board |

## Layer B (3)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T22 | **beam.pull_request loses merge-in, and lym beam ready waits at the pull request under review** | [`beam-pull-request-modes`](design-beam-pull-request-modes.md) | darn | T24<br>T21 |  | 1d<br>2h | config, landing, batten |
| T23 | **Claude accounts: migrate retired keys, pick by quota about to expire, show accounts in the README Settings** | [`claude-account-followups`](design-claude-account-followups.md) | darn | T24<br>T21 |  | 6h<br>2h | claude, config, batten, board, gate |
| T25 | **Fabric removes every branch a pair made, keeps another run's landing commit, and opens one repository handle per run listing** | [`fabric-branch-and-handle`](design-fabric-branch-and-handle.md) | darn | T12<br>T21 |  | 1d<br>2h | fabric, batten, dobby |

## Layer C (1)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T20 | **lym gate test selects one test of any tier, prints every finding and names memory holders** | [`gate-filter-report-fixes`](design-gate-filter-report-fixes.md) | darn | T39<br>T8<br>T28 |  | 9h<br>1h | gate, dotnet |

## Layer D (1)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T26 | **Cold gate fixer updates a stale allowlist entry instead of changing behaviour** | [`cold-fixer-changes-behaviour`](design-cold-fixer-changes-behaviour.md) | darn | T20 |  | 8h<br>2h | gate |

## Done (1)

| # | Entry | Slug | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- |
| T10 | **Fixer and reviewer stencils close their red-check, throwaway-repository, records-git, merge-base and before-checkout gaps** | [`fixer-stencil-rules`](design-fixer-stencil-rules.md) | 9h<br>2h | burler, stencil, process, webster |
