loom halted blocked at Finalize

```
landing stop: landing gate's only failures are test packages over their time budget: github.com/Knatte18/loomyard/internal/loomcli, after merging parent branch "main", so no rerun or fixer runs; output: /home/knatte/Code/loomyard-LYMHUB/landing-lock-rerun-waste/.lym/verify/verify-8.log; way forward: send the run back to cut each named package's tests to a few broad ones under PATTERN-test-speed, then resume it; the budget finding in the output names each package's measured times, budget and slowest tests
```

producer: Finalize
state: blocked
anomaly: escalation-to-human
history_entries: 18
trace_file: /home/knatte/Code/loomyard-LYMHUB/landing-lock-rerun-waste/.lym/logs/trace-20261204T065537Z-a04e6bfbddb8ff51-449404.log

history:
- Preflight / done / 2026-12-03T20:01:32Z
- Record-Write / done / 2026-12-03T20:01:37Z
- Drift-Baseline / skipped / 2026-12-03T20:01:40Z
- Drift-Await / skipped / 2026-12-03T20:01:40Z
- Drift-Expect / skipped / 2026-12-03T20:01:40Z
- Darn-Write / done / 2026-12-04T06:33:51Z
- Drift-Verify / skipped / 2026-12-04T06:33:52Z
- Code-Bouncer / stuck / 2026-12-04T06:34:11Z / routed to Code-Burler-Review
- Code-Burler-Review / stuck / 2026-12-04T06:39:32Z / routed to Code-Burler-Fix
- Code-Burler-Fix / stuck / 2026-12-04T06:46:12Z / routed to Code-Bouncer
- Code-Bouncer / stuck / 2026-12-04T06:46:42Z / routed to Code-Burler-Review
- Code-Burler-Review / stuck / 2026-12-04T06:49:10Z / routed to Code-Burler-Fix
- Code-Burler-Fix / stuck / 2026-12-04T06:53:38Z / routed to Code-Bouncer
- Code-Bouncer / done / 2026-12-04T06:54:05Z
- Drift-Recheck / skipped / 2026-12-04T06:54:07Z
- Describe / done / 2026-12-04T06:55:35Z
- PR-Review / done / 2026-12-04T06:55:37Z
- Finalize / stuck / 2026-12-04T08:01:39Z
