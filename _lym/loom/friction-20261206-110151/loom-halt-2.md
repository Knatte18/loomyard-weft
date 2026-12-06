loom halted blocked at Finalize

```
landing stop: landing gate's only failures are test packages over their time budget: github.com/Knatte18/loomyard/internal/loomcli, after merging parent branch "main", so no rerun or fixer runs; output: /home/knatte/Code/loomyard-LYMHUB/language-literal-sweep/.lym/verify/verify-8.log; way forward: send the run back to cut each named package's tests to a few broad ones under PATTERN-test-speed, then resume it; the budget finding in the output names each package's measured times, budget and slowest tests
```

producer: Finalize
state: blocked
anomaly: escalation-to-human
history_entries: 16
trace_file: /home/knatte/Code/loomyard-LYMHUB/language-literal-sweep/.lym/logs/trace-20261206T093052Z-f66b97ea3db002ea-1544879.log

history:
- Preflight / done / 2026-12-05T21:10:53Z
- Record-Write / done / 2026-12-05T21:10:54Z
- Drift-Baseline / skipped / 2026-12-05T21:10:56Z
- Drift-Await / skipped / 2026-12-05T21:10:56Z
- Drift-Expect / skipped / 2026-12-05T21:10:56Z
- Darn-Write / done / 2026-12-05T21:30:01Z
- Drift-Verify / skipped / 2026-12-05T21:30:02Z
- Code-Bouncer / stuck / 2026-12-05T21:30:26Z / routed to Code-Burler-Review
- Code-Burler-Review / stuck / 2026-12-05T21:36:11Z / routed to Code-Burler-Fix
- Code-Burler-Fix / stuck / 2026-12-05T21:41:25Z / routed to Code-Bouncer
- Code-Bouncer / awaiting / 2026-12-05T21:41:55Z
- Code-Bouncer / done / 2026-12-05T21:43:22Z
- Drift-Recheck / skipped / 2026-12-05T21:43:23Z
- Describe / done / 2026-12-05T21:44:42Z
- PR-Review / done / 2026-12-05T21:44:43Z
- Finalize / stuck / 2026-12-06T09:30:50Z
