## Goal

```markdown
## Seen

`docs/research/gate-cpu-study.md` (2026-11-30), from single five-minute windows:
the hub's tmux server and the services under it took 12 % of busy CPU.
`lym` outside test binaries took 210 CPU-seconds in 280 s: `loom step` 77, `beam dobby` 40, `batten overview` 34, `creel daemon` 16.
One `lym loom step` process ran at 100 to 126 % of a CPU for about 50 s.
A third of all CPU time is kernel time, with about 1 200 processes and threads created per second while gates run.

## Idea

A darn docs run profiles what `lym loom step` computes at a full CPU, and what `beam dobby`, `batten overview` and `creel daemon` spend while idle, with CPU profiles over two windows of at most 10 minutes each.
It proposes fixes as notes in this project.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-11-30): Measure from /proc counters, not CPU profiles

Decision: No sysctl change and no perf: the run measures the hub services' CPU from /proc counters (pidstat, two windows of at most 10 min each) and lym's trace logs, and says so in the report. If a service proves worth profiling, the report proposes a pprof hook in lym as a follow-up.

Rationale: perf is refused for the run's user (perf_event_paranoid=4); changing kernel settings is an operator step outside lym, and counters suffice to rank the services.

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria
