# Research: what uses the CPU in the hub's services

Adds `docs/research/hub-services-cpu-profile.md` and its line in `docs/research/README.md`; no code changes.
It follows `docs/research/gate-cpu-study.md`, which saw the long-lived services take 12 % of busy CPU and one `lym loom step` run at a full CPU.

Findings, from two windows of about ten minutes:

- The dropped-entry check on a decision record walks the records history in-process.
  `lym loom validate-discussion` took 37.6 s of wall and 44.6 CPU-seconds.
- `beam dobby` works in bursts of about 1.2 CPU-seconds, and `batten overview` uses 10 to 12 % of a CPU
  judging the same runs again.
- `creel daemon` uses about 10 % of a CPU in a busy hub, and `reed watchdog` rereads a 194 MB transcript.
- The dobby logs `pair removed` for landed pairs that stay on disk.

The report ranks the fixes and proposes a pprof hook in `lym`.

## Design decisions

- No CPU profiles were taken: `perf` is refused to the user (`kernel.perf_event_paranoid=4`),
  and no kernel setting was changed.
  The figures are `/proc` counters, `pidstat`, `lym`'s logs, and one timed run each of `lym beam status -vv`
  and `lym loom validate-discussion -vv`.
- Causes read from the code and not measured are marked as such in the report.

## Merge danger

**Door:** two-way
**Blast radius:** docs
