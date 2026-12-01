# P5 Bug and enhancement wave of 2026-12-01: notes bundled into darn tasks by package

Rendered 2026-12-01 15:07 UTC; every age below is as of then.
Under: [Board](README.md).

[`bug-wave-2026-12`](design-bug-wave-2026-12.md) · Age 5m · Owner `neve`

Groups the darn tasks bundled from the board's bug and enhancement notes on 2026-12-01, each bundle holding notes whose fixes touch the same packages (operator, 2026-12-01).

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Ready (1)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T10 | **Fixer and reviewer stencils close their red-check, throwaway-repository, records-git, merge-base and before-checkout gaps** | [`fixer-stencil-rules`](design-fixer-stencil-rules.md) | darn |  | 3 | 6h<br>1m | burler, stencil, process, webster |

## Layer A (3)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T15 | **Code-Bouncer escalations settle on one decision by the right decider, and a failed arbiter spawn is reported at once** | [`circling-decision-routes`](design-circling-decision-routes.md) | darn | T11 |  | 1d<br>0m | shed, stencil, loom, arbiter |
| T18 | **Webster report, record-batch and recover-batch accept what an agent writes and let a parent decision clear a failed batch** | [`webster-batch-recovery`](design-webster-batch-recovery.md) | darn | T9<br>T10 |  | 6h<br>0m | webster |
| T19 | **Drift halts that need no human: renamed tests followed, slow capture child retried and reaped, amend admitted while Darn-Write is stuck** | [`drift-halt-fixes`](design-drift-halt-fixes.md) | darn | T11 |  | 6h<br>0m | drift, darn |

## Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T13 | **Plan review checks cards against what governs them, and the plan fix loop escalates instead of spinning** | [`plan-review-loop`](design-plan-review-loop.md) | darn | T10<br>T15<br>T11 |  | 6h<br>0m | burler, stencil, loom, config |

## Layer D (1)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T20 | **lym gate test selects one test of any tier, prints every finding and names memory holders** | [`gate-filter-report-fixes`](design-gate-filter-report-fixes.md) | darn | T2<br>T9<br>T39 |  | 6h<br>0m | gate, dotnet |

## Layer E (1)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T26 | **Cold gate fixer updates a stale allowlist entry instead of changing behaviour** | [`cold-fixer-changes-behaviour`](design-cold-fixer-changes-behaviour.md) | darn | T20 |  | 6h<br>0m | gate |

## Draft (4)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T21 | `draft` **Config reconcile reports and migrates stale or misplaced beam values, and the board drops a moved key only once the prime holds it** | [`beam-config-migrate`](design-beam-config-migrate.md) | darn | T24 |  | 1d<br>0m | config, reconcile, board |
| T22 | `draft` **beam.pull_request loses merge-in, and lym beam ready waits at the pull request under review** | [`beam-pull-request-modes`](design-beam-pull-request-modes.md) | darn | T24<br>T21 |  | 1d<br>0m | config, landing, batten |
| T23 | `draft` **Claude accounts: migrate retired keys, pick by quota about to expire, show accounts in the README Settings** | [`claude-account-followups`](design-claude-account-followups.md) | darn | T24<br>T21 |  | 3h<br>0m | claude, config, batten, board, gate |
| T25 | `draft` **Fabric removes every branch a pair made, keeps another run's landing commit, and opens one repository handle per run listing** | [`fabric-branch-and-handle`](design-fabric-branch-and-handle.md) | darn | T12<br>T21 |  | 1d<br>0m | fabric, batten, dobby |
