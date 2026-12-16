loom halted blocked at Code-Bouncer

```
bounce budget exhausted for Code-Bouncer; way forward: run "lym loom resume" in the task worktree: the resume grants the row one more budget; a goto keeps the spent budget and grants none
```

producer: Code-Bouncer
state: blocked
anomaly: bounce-budget-exhausted
history_entries: 11
trace_file: /home/knatte/Code/loomyard-LYMHUB/account-ledger-lock-order/.lym/logs/trace-20261216T120051Z-b13eda5f7e85e993-3086926.log

history:
- Preflight / done / 2026-12-16T11:51:06Z
- Record-Write / done / 2026-12-16T11:51:09Z
- Drift-Baseline / skipped / 2026-12-16T11:51:11Z
- Drift-Await / skipped / 2026-12-16T11:51:14Z
- Drift-Expect / skipped / 2026-12-16T11:51:15Z
- Darn-Write / done / 2026-12-16T11:56:45Z
- Drift-Verify / skipped / 2026-12-16T11:56:48Z
- Code-Bouncer / stuck / 2026-12-16T11:57:16Z / routed to Code-Burler-Review
- Code-Burler-Review / stuck / 2026-12-16T12:00:32Z / routed to Code-Burler-Fix
- Code-Burler-Fix / stuck / 2026-12-16T12:00:47Z / routed to Code-Bouncer
- Code-Bouncer / stuck / 2026-12-16T12:30:55Z
