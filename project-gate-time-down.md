# P1 Cut gate, test and verify time

Rendered 2026-12-01 17:11 UTC; every age below is as of then.
Under: [Board](README.md).

[`gate-time-down`](design-gate-time-down.md) · Age 23h · Owner `neve`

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

| # | Task | Slug | Recipe | At | Owner | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **Finalize batch wait and its timing** | [`finalize-wait-and-timing`](design-finalize-wait-and-timing.md) | darn | Code-Burler-Fix | neve | 53m<br>48m | landing, report |

## Ready (1)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T8 | **Run gates before Finalize over changed packages only** | [`gate-diff-own-packages`](design-gate-diff-own-packages.md) | darn |  | 1 | 41m<br>41m | gate, config |

## Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T27 | **Gate reuses a pass of the same tree** | [`gate-reuse-same-tree`](design-gate-reuse-same-tree.md) | darn | T8 |  | 33m<br>32m | gate, landing |

## Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T28 | **Changed paths pick review depth and gate scope** | [`risk-tier-by-paths`](design-risk-tier-by-paths.md) | darn | T27 |  | 33m<br>32m | gate, burler, config |

## Layer E (1)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T11 | **Gate run record shows a memory guard kill** | [`gate-record-guard-kill`](design-gate-record-guard-kill.md) | darn | T20<br>T26 |  | 53m<br>37m | gate |

## Done (1)

| # | Entry | Slug | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- |
| T9 | **Card gate passes a card that breaks a repository-wide guard, found only at the batch gate** | [`card-gate-skips-repo-wide-guards`](design-card-gate-skips-repo-wide-guards.md) | 8h<br>4h | gate, webster |
