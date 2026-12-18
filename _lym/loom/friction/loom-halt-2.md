loom halted blocked at Code-Burler-Fix

```
bounce budget exhausted for Code-Burler-Fix; way forward: run "lym loom resume" in the task worktree: the resume grants the row one more budget; a goto keeps the spent budget and grants none
```

producer: Code-Burler-Fix
state: blocked
anomaly: bounce-budget-exhausted
history_entries: 14
trace_file: /home/knatte/Code/loomyard-LYMHUB/raddle-approval-twice-to-orch/.lym/logs/trace-20261218T152624Z-4e5b8345a36c2c26-4075952.log

history:
- Preflight / done / 2026-12-18T15:00:18Z
- Record-Write / done / 2026-12-18T15:00:22Z
- Drift-Baseline / skipped / 2026-12-18T15:00:28Z
- Drift-Await / skipped / 2026-12-18T15:00:32Z
- Drift-Expect / skipped / 2026-12-18T15:00:39Z
- Darn-Write / done / 2026-12-18T15:06:57Z
- Drift-Verify / skipped / 2026-12-18T15:06:59Z
- Code-Bouncer / stuck / 2026-12-18T15:07:18Z / routed to Code-Burler-Review
- Code-Burler-Review / stuck / 2026-12-18T15:11:01Z / routed to Code-Burler-Fix
- Code-Burler-Fix / stuck / 2026-12-18T15:21:50Z / routed to Code-Bouncer
- Code-Bouncer / stuck / 2026-12-18T15:21:54Z
- Code-Bouncer / stuck / 2026-12-18T15:22:02Z / routed to Code-Burler-Review
- Code-Burler-Review / stuck / 2026-12-18T15:26:21Z / routed to Code-Burler-Fix
- Code-Burler-Fix / stuck / 2026-12-18T15:37:53Z
