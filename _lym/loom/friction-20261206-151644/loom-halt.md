loom halted blocked at Code-Bouncer

```
bounce budget exhausted for Code-Bouncer; way forward: run "lym loom resume" in the task worktree: the resume grants the row one more budget; a goto keeps the spent budget and grants none
```

producer: Code-Bouncer
state: blocked
anomaly: bounce-budget-exhausted
history_entries: 14
trace_file: /home/knatte/Code/loomyard-LYMHUB/python-farm/.lym/logs/trace-20261206T144243Z-77d365ee375d1dde-2432344.log

history:
- Preflight / done / 2026-12-06T13:26:14Z
- Record-Write / done / 2026-12-06T13:26:15Z
- Drift-Baseline / skipped / 2026-12-06T13:26:15Z
- Drift-Await / skipped / 2026-12-06T13:26:15Z
- Drift-Expect / skipped / 2026-12-06T13:26:15Z
- Darn-Write / done / 2026-12-06T14:01:26Z
- Drift-Verify / skipped / 2026-12-06T14:01:27Z
- Code-Bouncer / stuck / 2026-12-06T14:01:50Z / routed to Code-Burler-Review
- Code-Burler-Review / stuck / 2026-12-06T14:10:26Z / routed to Code-Burler-Fix
- Code-Burler-Fix / stuck / 2026-12-06T14:21:08Z / routed to Code-Bouncer
- Code-Bouncer / stuck / 2026-12-06T14:21:10Z / routed to Code-Burler-Review
- Code-Burler-Review / stuck / 2026-12-06T14:29:46Z / routed to Code-Burler-Fix
- Code-Burler-Fix / stuck / 2026-12-06T14:42:43Z / routed to Code-Bouncer
- Code-Bouncer / stuck / 2026-12-06T14:42:44Z
