## Goal

```markdown
## Seen (2026-11-30)

`lym report timing --since 2026-10-26 --by week` over landed darn runs, active time with machine sleep left out:

| Week | Runs | Median | Mean | write | review | publish-finalize + land |
|---|---|---|---|---|---|---|
| 2026-W44 | 121 | 28m | 42m | 16m | 17m | 8m |
| 2026-W45 | 214 | 36m | 79m | 42m | 16m | 19m |
| 2026-W46 | 95 | 39m | 91m | 41m | 36m | 10m |
| 2026-W47 | 129 | 47m | 67m | 33m | 25m | 4m |
| 2026-W48 | 198 | 63m | 76m | 32m | 27m | 15m |

The median has risen every week.
The report gives no profile per run and does not split a phase's time into work and waiting.

## Operator decision (2026-11-30)

Find out why darn runs got slower; the operator suspects much of it is waiting in the gate.

## Idea

A study, no code change. For landed darn runs of weeks 2026-W44 to 2026-W48 on this hub, report per week:

- the profile mix (`docs`, `speed`, `light`, `solid`, `wide`) and the median active time per profile, so a changed mix is told apart from slower runs;
- per row, time spent waiting for a gate slot apart from time a gate ran, and how many gate passes each run made and over which tiers and packages;
- the number of runs in flight at once and the machine load, where the records hold them;
- what else grew: agent turns, review rounds, landing queue waits.

Name the largest causes by the minutes they add, each backed by the records it was read from.
Read only records lym already keeps (run records, gate records, traces, the systemd journal); run no tests, trials or benches.
Write the report under `docs/research/` and add it to that directory's README.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria
