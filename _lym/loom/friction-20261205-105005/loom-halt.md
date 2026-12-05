loom halted blocked at Finalize

```
landing stop: landing gate's only failures are test packages over their time budget: github.com/Knatte18/loomyard/cmd/lym, github.com/Knatte18/loomyard/internal/battencli, after merging parent branch "main", so no rerun or fixer runs; output: /home/knatte/Code/loomyard-LYMHUB/gocache-trim-auto/.lym/verify/verify-7.log; way forward: send the run back to cut each named package's tests to a few broad ones under PATTERN-test-speed, then resume it; the budget finding in the output names each package's measured times, budget and slowest tests
```

producer: Finalize
state: blocked
anomaly: escalation-to-human
history_entries: 19
trace_file: /home/knatte/Code/loomyard-LYMHUB/gocache-trim-auto/.lym/logs/trace-20261205T103005Z-313e4dbac0b1ba03-295081.log

history:
- Preflight / done / 2026-12-05T10:07:23Z
- Record-Write / done / 2026-12-05T10:07:23Z
- Drift-Baseline / skipped / 2026-12-05T10:07:24Z
- Drift-Await / skipped / 2026-12-05T10:07:24Z
- Drift-Expect / skipped / 2026-12-05T10:07:24Z
- Darn-Write / done / 2026-12-05T10:12:49Z
- Drift-Verify / skipped / 2026-12-05T10:12:49Z
- Code-Bouncer / stuck / 2026-12-05T10:13:11Z / routed to Code-Burler-Review
- Code-Burler-Review / stuck / 2026-12-05T10:17:02Z / routed to Code-Burler-Fix
- Code-Burler-Fix / stuck / 2026-12-05T10:19:35Z / routed to Code-Bouncer
- Code-Bouncer / awaiting / 2026-12-05T10:20:00Z
- Code-Bouncer / stuck / 2026-12-05T10:21:19Z / routed to Code-Burler-Review
- Code-Burler-Review / stuck / 2026-12-05T10:23:27Z / routed to Code-Burler-Fix
- Code-Burler-Fix / stuck / 2026-12-05T10:28:12Z / routed to Code-Bouncer
- Code-Bouncer / done / 2026-12-05T10:28:33Z
- Drift-Recheck / skipped / 2026-12-05T10:28:33Z
- Describe / done / 2026-12-05T10:30:04Z
- PR-Review / done / 2026-12-05T10:30:05Z
- Finalize / stuck / 2026-12-05T10:40:03Z
