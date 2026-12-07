loom halted blocked at Code-Bouncer

```
bounce budget exhausted for Code-Bouncer; way forward: run "lym loom resume" in the task worktree: the resume grants the row one more budget; a goto keeps the spent budget and grants none
```

producer: Code-Bouncer
state: blocked
anomaly: bounce-budget-exhausted
history_entries: 11
trace_file: /home/knatte/Code/loomyard-LYMHUB/redfirst-dotnet-clr-crash/.lym/logs/trace-20261207T165058Z-316ab18a6c12537a-3848616.log

history:
- Preflight / done / 2026-12-07T16:17:28Z
- Record-Write / done / 2026-12-07T16:17:34Z
- Drift-Baseline / skipped / 2026-12-07T16:17:43Z
- Drift-Await / skipped / 2026-12-07T16:17:44Z
- Drift-Expect / skipped / 2026-12-07T16:17:44Z
- Darn-Write / done / 2026-12-07T16:30:34Z
- Drift-Verify / skipped / 2026-12-07T16:30:38Z
- Code-Bouncer / stuck / 2026-12-07T16:31:12Z / routed to Code-Burler-Review
- Code-Burler-Review / stuck / 2026-12-07T16:35:52Z / routed to Code-Burler-Fix
- Code-Burler-Fix / stuck / 2026-12-07T16:50:57Z / routed to Code-Bouncer
- Code-Bouncer / stuck / 2026-12-07T16:50:59Z
