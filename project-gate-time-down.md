# P1 Cut gate, test and verify time

Rendered 2026-12-02 18:37 UTC; every age below is as of then.
Under: [Board](README.md).

[`gate-time-down`](design-gate-time-down.md) · Age 2d · Lane `fast` · Owner `neve`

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
| T4 | **A landing runs tier0 whole when its change touches more than Go code**<br>• Narrowed tier0 for Go-only changes; whole tier0 for any other file outside docs and for every beam landing | [`main-whole-tier0-run`](design-main-whole-tier0-run.md) | darn · light | landing · Finalize | neve |  | 2d<br>35m | gate, landing |

## Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E2 |  | **lym gate report shows gate fixer time, hand-backs and timeouts**<br>• Extend lym gate report with the kept gate fixer episodes, the half fixer-outcome-record narrowed away | [`gate-report-fixer-episodes`](design-gate-report-fixer-episodes.md) |  | 19m<br>19m | gate, loom |

## Done (1)

| # | Entry | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| T6 | **Keep each gate fixer episode's start, end, outcome and reason durably** | [`fixer-outcome-record`](design-fixer-outcome-record.md) |  | 6h<br>5h | gate, report |
