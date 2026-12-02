# P1 Cut gate, test and verify time

Rendered 2026-12-02 11:21 UTC; every age below is as of then.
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

## Draft (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | `draft` **A budget-only gate result is never rerun, bisected or handed to a fixer, and every row gate halts on it** | [`budget-only-verdict-sites`](design-budget-only-verdict-sites.md)<br>[Sketch](decision-budget-only-verdict-sites.md) | darn · solid |  |  |  | 0m<br>0m | gate, landing, webster, weaver, loom |
| T10 | `draft` **The gate fails a touched Go test package over its time budget after one re-run, with hub-set exemptions** | [`budget-package-check`](design-budget-package-check.md)<br>[Sketch](decision-budget-package-check.md) | darn · solid | T2<br>T3 |  |  | 0m<br>0m | gate, pattern |

## Done (1)

| # | Entry | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| T4 | **The gate fails a Go test package over its 60 s time budget**<br>• `beam: autonomy false` | [`test-package-time-budget`](design-test-package-time-budget.md)<br>[Sketch](decision-test-package-time-budget.md) |  | 15h<br>1h | gate, testkit |
