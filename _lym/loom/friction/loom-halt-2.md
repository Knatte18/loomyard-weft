loom halted blocked at Finalize

```
landing stop: landing gate's only failures are test packages over their time budget: github.com/Knatte18/loomyard/internal/creelcli, after merging parent branch "main", so no rerun or fixer runs; output: /home/knatte/Code/loomyard-LYMHUB/creel-sender-tented-by-process/.lym/verify/verify-8.log; way forward: send the run back to cut each named package's tests to a few broad ones under PATTERN-test-speed, then resume it; the budget finding in the output names each package's measured times, budget and slowest tests
```

producer: Finalize
state: blocked
anomaly: escalation-to-human
history_entries: 15
trace_file: /home/knatte/Code/loomyard-LYMHUB/creel-sender-tented-by-process/.lym/logs/trace-20261216T133139Z-72116ad40a2acaea-240741.log

history:
- Preflight / done / 2026-12-16T13:06:07Z
- Record-Write / done / 2026-12-16T13:06:09Z
- Drift-Baseline / skipped / 2026-12-16T13:06:11Z
- Drift-Await / skipped / 2026-12-16T13:06:12Z
- Drift-Expect / skipped / 2026-12-16T13:06:14Z
- Darn-Write / done / 2026-12-16T13:15:34Z
- Drift-Verify / skipped / 2026-12-16T13:15:35Z
- Code-Bouncer / stuck / 2026-12-16T13:18:50Z / routed to Code-Burler-Review
- Code-Burler-Review / stuck / 2026-12-16T13:22:04Z / routed to Code-Burler-Fix
- Code-Burler-Fix / stuck / 2026-12-16T13:24:06Z / routed to Code-Bouncer
- Code-Bouncer / done / 2026-12-16T13:24:22Z
- Drift-Recheck / skipped / 2026-12-16T13:24:24Z
- Describe / done / 2026-12-16T13:25:15Z
- PR-Review / done / 2026-12-16T13:25:17Z
- Finalize / stuck / 2026-12-16T13:31:38Z / repeats 1, last at 2026-12-16T13:38:39Z
