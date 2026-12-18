loom halted blocked at Code-Burler-Fix

```
bounce budget exhausted for Code-Burler-Fix; way forward: run "lym loom resume" in the task worktree: the resume grants the row one more budget; a goto keeps the spent budget and grants none
```

producer: Code-Burler-Fix
state: blocked
anomaly: bounce-budget-exhausted
history_entries: 17
trace_file: /home/knatte/Code/loomyard-LYMHUB/loomcli-core-landing-wiring/.lym/logs/trace-20261218T123048Z-0803d27b1e500dfb-1137038.log

history:
- Preflight / done / 2026-12-18T10:46:25Z
- Record-Write / done / 2026-12-18T10:46:28Z
- Drift-Baseline / skipped / 2026-12-18T10:46:30Z
- Drift-Await / skipped / 2026-12-18T10:46:32Z
- Drift-Expect / skipped / 2026-12-18T10:46:33Z
- Darn-Write / done / 2026-12-18T11:39:44Z
- Drift-Verify / skipped / 2026-12-18T11:39:49Z
- Code-Bouncer / stuck / 2026-12-18T11:40:14Z / routed to Code-Burler-Review
- Code-Burler-Review / stuck / 2026-12-18T11:47:14Z / routed to Code-Burler-Fix
- Code-Burler-Fix / stuck / 2026-12-18T12:04:32Z / routed to Code-Bouncer
- Code-Bouncer / stuck / 2026-12-18T12:04:35Z
- Code-Bouncer / stuck / 2026-12-18T12:04:51Z / routed to Code-Burler-Review
- Code-Burler-Review / stuck / 2026-12-18T12:10:58Z / routed to Code-Burler-Fix
- Code-Burler-Fix / stuck / 2026-12-18T12:23:26Z
- Code-Burler-Review / goto / 2026-12-18T12:23:48Z
- Code-Burler-Review / stuck / 2026-12-18T12:30:46Z / routed to Code-Burler-Fix
- Code-Burler-Fix / stuck / 2026-12-18T12:36:59Z
