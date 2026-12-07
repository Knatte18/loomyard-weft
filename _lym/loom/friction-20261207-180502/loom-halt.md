loom halted blocked at Code-Bouncer

```
bounce budget exhausted for Code-Bouncer; way forward: run "lym loom resume" in the task worktree: the resume grants the row one more budget; a goto keeps the spent budget and grants none
```

producer: Code-Bouncer
state: blocked
anomaly: bounce-budget-exhausted
history_entries: 11
trace_file: /home/knatte/Code/loomyard-LYMHUB/typescript-scope-row/.lym/logs/trace-20261207T164328Z-81a82520700269a1-3569173.log

history:
- Preflight / done / 2026-12-07T15:47:17Z
- Record-Write / done / 2026-12-07T15:47:18Z
- Drift-Baseline / skipped / 2026-12-07T15:47:20Z
- Drift-Await / skipped / 2026-12-07T15:47:20Z
- Drift-Expect / skipped / 2026-12-07T15:47:21Z
- Darn-Write / done / 2026-12-07T16:09:38Z
- Drift-Verify / skipped / 2026-12-07T16:09:40Z
- Code-Bouncer / stuck / 2026-12-07T16:10:08Z / routed to Code-Burler-Review
- Code-Burler-Review / stuck / 2026-12-07T16:17:29Z / routed to Code-Burler-Fix
- Code-Burler-Fix / stuck / 2026-12-07T16:43:26Z / routed to Code-Bouncer
- Code-Bouncer / stuck / 2026-12-07T16:43:30Z
