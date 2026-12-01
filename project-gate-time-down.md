# P1 Cut gate, test and verify time

Rendered 2026-12-01 20:21 UTC; every age below is as of then.
Under: [Board](README.md).

[`gate-time-down`](design-gate-time-down.md) · Age 1d · Owner `neve`

The findings and fixes that bring gate, test and verify time back down

## Aim

Bring the time darn and tapestry runs spend in test gates back down: verify gates in `Darn-Write` and `Code-Burler-Fix`, agents' own gate calls, slot waits and the `Finalize` gate.

## Sources

- `docs/research/darn-slowdown-study.md`: the median darn run went from 29 to 64 minutes from W44 to W48, mostly gate time.
- `gate-cpu-study`: where gate CPU time goes and ranked ways to cut it, including whether `6c5727df0` (one test binary per package) caused the W44 to W45 jump.

Each finding is its own note in this project; the operator promotes and releases them.

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T6 | **Risk rank lays the whole review profile, and the risk budget code meets its patterns** | [`risk-budget-full-profile`](design-risk-budget-full-profile.md) | darn | Darn-Write | neve |  | 1h<br>5m | loom, gate, profiles |

## Ready (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T9 | **Patterns and review rubrics ask for few broad tests, never one per case** | [`tests-broad-not-every-corner`](design-tests-broad-not-every-corner.md) | darn |  | 3 |  | 5m<br>0m | pattern, gate, testkit, stencil, burler, loom |

## Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T10 | **Cut the Go test packages over one minute to broad tests** | [`cut-slow-test-packages`](design-cut-slow-test-packages.md) | darn | T9 |  |  | 3m<br>0m | testkit |

## Layer C (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T11 | **Gate run record shows a memory guard kill** | [`gate-record-guard-kill`](design-gate-record-guard-kill.md) | darn | T20<br>T26 |  |  | 4h<br>3h | gate |

## Draft (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T12 | `draft` **Finalize runs only tier2, which has no test result cache** | [`finalize-tier2-no-cache`](design-finalize-tier2-no-cache.md) | darn |  |  |  | 0m<br>0m | gate |

## Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E14 |  | **The gate fails a Go test package over its 60 s time budget** | [`test-package-time-budget`](design-test-package-time-budget.md) |  | 3m<br>3m | gate, testkit |
