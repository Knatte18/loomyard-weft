# P1 Cut gate, test and verify time

Rendered 2026-12-01 19:26 UTC; every age below is as of then.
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
| T28 | **Changed paths pick review depth and gate scope** | [`risk-tier-by-paths`](design-risk-tier-by-paths.md) | darn | halted · Code-Bouncer | neve |  | 2h<br>1h | gate, burler, config |

## Layer D (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T11 | **Gate run record shows a memory guard kill** | [`gate-record-guard-kill`](design-gate-record-guard-kill.md) | darn | T20<br>T26 |  |  | 3h<br>2h | gate |

## Bugs (1)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| B4 |  | **Risk budget code meets the segment, key-name and refusal patterns**<br>• Three pattern gaps risk-tier-by-paths landed with: a repeated segment literal, literal key names, untested refusals. | [`risk-budget-pattern-gaps`](design-risk-budget-pattern-gaps.md) | T28 |  | 0m<br>0m | loom, gate |

## Enhancements (1)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| E14 |  | **Risk rank lays the whole review profile, not only the budget**<br>• A path-ranked change takes every loom.code key of its profile, such as reviewer_model and reviewer_fan. | [`risk-profile-full-block`](design-risk-profile-full-block.md) | T28 |  | 21m<br>21m | loom, profiles |
