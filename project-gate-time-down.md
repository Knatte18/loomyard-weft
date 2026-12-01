# P1 Cut gate, test and verify time

Rendered 2026-12-01 14:21 UTC; every age below is as of then.
Under: [Board](README.md).

[`gate-time-down`](design-gate-time-down.md) · Age 21h · Owner `neve`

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
| T2 | **gatecli tests stay under the gate memory cap and keep their farm host under load** | [`gatecli-tests-memory-farm`](design-gatecli-tests-memory-farm.md) | darn | starting · Worktree-Create | neve | 4h<br>2h | gate |

## Ready (2)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T8 | **Study why Finalize took about 45 minutes a run on 2026-12-01** | [`finalize-time-study`](design-finalize-time-study.md) | darn · docs |  | 1 | 2h<br>2h | gate, landing |
| T9 | **Card gate passes a card that breaks a repository-wide guard, found only at the batch gate** | [`card-gate-skips-repo-wide-guards`](design-card-gate-skips-repo-wide-guards.md) | darn |  | 2 | 5h<br>2h | gate, webster |

## Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T10 | **Gate wall time is one package long: cut fabricengine tests serial tail** | [`split-slow-test-packages`](design-split-slow-test-packages.md) | darn · light | T22 |  | 2d<br>17h | gate, fabric |
