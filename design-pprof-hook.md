# Add a CPU profile hook to lym

`pprof-hook` · Note · enhancement, loom

Depends on: [`hub-services-cpu-profile`](design-hub-services-cpu-profile.md)

`lym` has no pprof hook, and `perf` is refused to the user (`kernel.perf_event_paranoid=4`), so the services' in-process CPU cannot be split.

Fix idea: an environment variable naming a directory, under which a `lym` process writes its CPU profile on exit or on a signal. Worth profiling first: the dobby, the overview and the dropped-entry history check.

Evidence: `docs/research/hub-services-cpu-profile.md`.

## Operator (2026-11-30)

Waits for `hub-services-cpu-profile` to land.
The operator doubts it is worth it: a hook of its own is overkill for this.
Remove it unless that run's figures show the hub services spend a large share of the CPU.
