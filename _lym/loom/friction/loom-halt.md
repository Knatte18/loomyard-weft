loom halted blocked at Darn-Write

```
# Stop: seedHaltedRun already sets its autonomy through configengine No code change. The requested change is already on main. ## Outdated request The request: `seedHaltedRun` in `internal/viewcli/hubs_test.go` should stop writing the beam module's config with `hubforge.SeedBoltConfig` and the literal `autonomy: halts`. It should instead set `dobbyengine.AutonomyKey` to the halts level through `configengine.Set` over `dobbyengine.ConfigSpec()`. ## What overtook it Commits 28dabdb57 and 87eb95633 already made this change. `seedHaltedRun` now calls `configengine.Set(fabricengine.ConfigDirs(h.Location), dobbyengine.ConfigSpec(), configengine.LayerDefault, level)`, with `level` setting `dobbyengine.AutonomyKey` to `beamsetting.AutonomyHalts`. No `hubforge.SeedBoltConfig` call or `autonomy: halts` literal remains anywhere in `internal/viewcli`. With nothing left to fix, no test can fail before a fix, so the request closes with no change. ## Design decisions - Closed with no change, as the recorded decision directs: the change is already on main. ## Merge danger **Door:** two-way **Blast radius:** none; way forward: record the answer with "lym loom decision add", then run "lym loom resume"; once the task's scope is closed, record the call instead as a ruling with "lym loom decision rule", saying the scope is closed and filing only work the run does not do as a board note in the task's project, then run "lym loom resume"
```

producer: Darn-Write
state: blocked
anomaly: escalation-to-human
history_entries: 6
trace_file: /home/knatte/Code/loomyard-LYMHUB/viewcli-halt-seed-config-set/.lym/logs/trace-20261215T091048Z-198712bf6f0bea6a-1895771.log

history:
- Preflight / done / 2026-12-15T09:10:47Z
- Record-Write / done / 2026-12-15T09:10:48Z
- Drift-Baseline / skipped / 2026-12-15T09:10:49Z
- Drift-Await / skipped / 2026-12-15T09:10:49Z
- Drift-Expect / skipped / 2026-12-15T09:10:50Z
- Darn-Write / stuck / 2026-12-15T09:14:26Z
