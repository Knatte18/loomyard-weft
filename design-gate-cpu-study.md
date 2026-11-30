# Study what uses the CPU in gate runs and how to cut test time

`gate-cpu-study` · Task · research, gate, testkit · starting · Worktree-Create

## Seen

`docs/research/darn-slowdown-study.md` (2026-11-30) found the median darn run went from 29 to 64 minutes, mostly in test gates.
It shows tests slow each other down under load: the machine's one-minute load rose from about 11 on 11-21 to 39 on 11-28 on 12 CPUs, with CPU idle down to 9 %.
The hub ran up to 8 runs before without that congestion (operator, 2026-11-30), so the study's rise in runs in flight does not explain it alone.
It leaves three things unexplained:

- A `Darn-Write` verify pass went from about 2 to about 7 minutes between W44 and W45, before gate run records began on 11-16.
- A tier1 run alone got 17 to 31 percent slower.
- What uses the CPU: compiling, test binaries, agent processes, or something else, such as build cache misses across worktrees.

## Idea

A study, landed as a report under `docs/research/`, with two parts.

### Why

Find what uses the machine's CPU during gate runs, and why each run now costs more CPU than before.
Read the records the hub and the machine already hold: gate run records, status histories, usage records, `sysstat`, Go build and test cache state per worktree, and the git history of the gate, testkit and Go toolchain settings between W44 and W48.
Explain the W44 to W45 jump and the slowdown of a run alone, naming the commit or setting where the records allow.

### What to do about it

Propose concrete, measured ways to cut test time and CPU use, such as:

- sharing the Go build and test cache across worktrees, or why it already is;
- fewer or narrower gate calls per run, the agents' own calls included;
- a smaller `Finalize` package set, beside what `darn-gate-time-cut` builds;
- splitting or speeding the slowest and most launched packages (`internal/loomcli`, `internal/webstercli`, `internal/pairteardown`, `internal/reedcli`, `internal/fabricengine`);
- `GOMAXPROCS`, `-p` and slot settings per tier;
- tests that spend their time waiting or sleeping.

Rank each by the minutes or CPU it saves and the work it takes, from the records.
Each becomes a note proposal in the report; the run files no note itself.

## Bounds

- At most 6 gate calls in all, each one tier1 run of a single named package set, to check a cache or flag hypothesis; no other test runs.
- At most 2 process samples of the machine during gate runs, each under 5 minutes.
- No change to production code, config or the hub's settings.
