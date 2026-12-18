loom halted blocked at Finalize

```
landing escalate: the fixer of Finalize found a fix that needs a decision the decision record does not make; report: /home/knatte/Code/loomyard-LYMHUB/gate-place-ignores-host-load/.lym/loom/Finalize-fixer-report.md; conflict: The landing gate's one failure is `internal/reedengine` `TestAddStrand_ThePaneRunsInAScopeHeldToTheTemplatesMemoryCap`, which ran on this machine after the farm skipped it. It found the pane's shell in `tmux-spawn-<uuid>.scope` with memory.max "max", not the 8 GiB cap. The task branch changes no file of `internal/reedengine` or `internal/proc`, nor anything they import for this path: its diff touches only `internal/gateslot`, `internal/gatecli/farmroute.go`, `lymnet/farmserve` and `lymnet/farmwire`. The same test, run alone through the tier 2 gate with `-count=5` on the merged tree, passed all five runs. The cause is a race in the existing pane capping, not in this change. The host's tmux links libsystemd and moves each new pane's forked child into its own `tmux-spawn-<uuid>.scope` before exec. `capPaneMemoryLocked` (`internal/reedengine/panememory.go`) reads `#{pane_pid}` once the new window exists, and that can be before the child finishes tmux's own scope move. Under load, which stood near 50 on this host during the gate, the cap's move into `lym-pane-<pid>.scope` can finish first. `proc.CapProcessMemory` then verifies the cap and returns success, and tmux's later move takes the shell out of the capped scope. Fixing this changes the pane-capping design in `internal/reedengine`, which the decision record doesn't cover. One option is to wait until the pane's cgroup is tmux's spawn scope before moving it. Another is to put a memory cap on tmux's spawn scope instead of moving the pane. Weakening the test would hide a real gap in the memory cap, so this fixer made no change. The decision needed: either re-run the landing gate as it is, since the failure is intermittent and not caused by this branch, or decide how pane capping should handle tmux's own spawn scope and fix that in its own task.; way forward: record the deciding decision with `lym loom decision add` in the task worktree, then `lym loom resume`; once the task's scope is closed, record the call as a ruling with `lym loom decision rule --by parent` and file only work the run does not do as a board note in the task's project, settle the conflict on the task branch so the record's decisions hold, then `lym loom resume`
```

producer: Finalize
state: blocked
anomaly: escalation-to-human
history_entries: 15
trace_file: /home/knatte/Code/loomyard-LYMHUB/gate-place-ignores-host-load/.lym/logs/trace-20261218T195811Z-7d001288c83568cf-2816432.log

history:
- Preflight / done / 2026-12-18T19:19:44Z
- Record-Write / done / 2026-12-18T19:19:49Z
- Drift-Baseline / skipped / 2026-12-18T19:19:55Z
- Drift-Await / skipped / 2026-12-18T19:19:59Z
- Drift-Expect / skipped / 2026-12-18T19:20:03Z
- Darn-Write / done / 2026-12-18T19:37:29Z
- Drift-Verify / skipped / 2026-12-18T19:37:33Z
- Code-Bouncer / stuck / 2026-12-18T19:38:05Z / routed to Code-Burler-Review
- Code-Burler-Review / stuck / 2026-12-18T19:43:18Z / routed to Code-Burler-Fix
- Code-Burler-Fix / stuck / 2026-12-18T19:56:19Z / routed to Code-Bouncer
- Code-Bouncer / done / 2026-12-18T19:56:39Z
- Drift-Recheck / skipped / 2026-12-18T19:56:45Z
- Describe / done / 2026-12-18T19:58:00Z
- PR-Review / done / 2026-12-18T19:58:06Z
- Finalize / stuck / 2026-12-18T20:07:59Z
