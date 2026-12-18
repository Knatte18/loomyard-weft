loom halted failed at Code-Burler-Fix

```
shedadapters: Code-Burler-Fix (burler-fix): round 1 has no accepted review; way forward: run "lym loom goto --to Code-Burler-Review", then "lym loom resume", in the task worktree
```

producer: Code-Burler-Fix
state: failed
anomaly: producer-hard-failure
history_entries: 14
trace_file: /home/knatte/Code/loomyard-LYMHUB/raddle-approval-twice-to-orch/.lym/logs/trace-20261218T153758Z-52945ca4a35571a0-124796.log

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
