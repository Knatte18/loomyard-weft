loom halted blocked at Finalize

```
landing stop: landing gate's only failures are test packages over their time budget: github.com/Knatte18/loomyard/internal/creelcli, after merging parent branch "main", so no rerun or fixer runs; output: /home/knatte/Code/loomyard-LYMHUB/creel-inject-external-no-stamp/.lym/verify/verify-5.log; way forward: send the run back to cut each named package's tests to a few broad ones under PATTERN-test-speed, then resume it; the budget finding in the output names each package's measured times, budget and slowest tests
```

producer: Finalize
state: blocked
anomaly: escalation-to-human
history_entries: 15
trace_file: /home/knatte/Code/loomyard-LYMHUB/creel-inject-external-no-stamp/.lym/logs/trace-20261216T074345Z-c53c88f3178d8424-667871.log

history:
- Preflight / done / 2026-12-16T07:13:39Z
- Record-Write / done / 2026-12-16T07:13:43Z
- Drift-Baseline / skipped / 2026-12-16T07:13:45Z
- Drift-Await / skipped / 2026-12-16T07:13:46Z
- Drift-Expect / skipped / 2026-12-16T07:13:47Z
- Darn-Write / done / 2026-12-16T07:19:17Z
- Drift-Verify / skipped / 2026-12-16T07:19:18Z
- Code-Bouncer / stuck / 2026-12-16T07:20:37Z / routed to Code-Burler-Review
- Code-Burler-Review / stuck / 2026-12-16T07:25:22Z / routed to Code-Burler-Fix
- Code-Burler-Fix / stuck / 2026-12-16T07:42:05Z / routed to Code-Bouncer
- Code-Bouncer / done / 2026-12-16T07:42:34Z
- Drift-Recheck / skipped / 2026-12-16T07:42:36Z
- Describe / done / 2026-12-16T07:43:42Z
- PR-Review / done / 2026-12-16T07:43:44Z
- Finalize / stuck / 2026-12-16T07:50:53Z
