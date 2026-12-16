loom halted blocked at Finalize

```
landing stop: landing gate's only failures are test packages over their time budget: github.com/Knatte18/loomyard/internal/creelcli, after merging parent branch "main", so no rerun or fixer runs; output: /home/knatte/Code/loomyard-LYMHUB/creelcli-tests-broad/.lym/verify/verify-5.log; way forward: send the run back to cut each named package's tests to a few broad ones under PATTERN-test-speed, then resume it; the budget finding in the output names each package's measured times, budget and slowest tests
```

producer: Finalize
state: blocked
anomaly: escalation-to-human
history_entries: 15
trace_file: /home/knatte/Code/loomyard-LYMHUB/creelcli-tests-broad/.lym/logs/trace-20261216T142323Z-634bc73509c575f4-2359461.log

history:
- Preflight / done / 2026-12-16T13:58:45Z
- Record-Write / done / 2026-12-16T13:58:48Z
- Drift-Baseline / skipped / 2026-12-16T13:58:51Z
- Drift-Await / skipped / 2026-12-16T13:58:53Z
- Drift-Expect / skipped / 2026-12-16T13:58:55Z
- Darn-Write / done / 2026-12-16T14:05:07Z
- Drift-Verify / skipped / 2026-12-16T14:05:09Z
- Code-Bouncer / stuck / 2026-12-16T14:05:27Z / routed to Code-Burler-Review
- Code-Burler-Review / stuck / 2026-12-16T14:11:00Z / routed to Code-Burler-Fix
- Code-Burler-Fix / stuck / 2026-12-16T14:16:59Z / routed to Code-Bouncer
- Code-Bouncer / done / 2026-12-16T14:17:19Z
- Drift-Recheck / skipped / 2026-12-16T14:17:22Z
- Describe / done / 2026-12-16T14:18:32Z
- PR-Review / done / 2026-12-16T14:18:34Z
- Finalize / stuck / 2026-12-16T14:23:21Z / repeats 1, last at 2026-12-16T14:29:12Z
