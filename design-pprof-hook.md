# Add a CPU profile hook to lym

`pprof-hook` · Note · enhancement, loom

`lym` has no pprof hook, and `perf` is refused to the user (`kernel.perf_event_paranoid=4`), so the services' in-process CPU cannot be split.

Fix idea: an environment variable naming a directory, under which a `lym` process writes its CPU profile on exit or on a signal. Worth profiling first: the dobby, the overview and the dropped-entry history check.

Evidence: `docs/research/hub-services-cpu-profile.md`.
