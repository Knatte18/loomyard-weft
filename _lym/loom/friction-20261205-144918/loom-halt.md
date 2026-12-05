loom halted blocked at Finalize

```
the task worktree has uncommitted changes before the merge-in: internal/gatecli/doc.go; commit or remove them on the task branch, then resume
```

producer: Finalize
state: blocked
anomaly: escalation-to-human
history_entries: 16
trace_file: /home/knatte/Code/loomyard-LYMHUB/gate-target-list-read-cost/.lym/logs/trace-20261205T132957Z-1f4cd3e18b88badb-2962820.log

history:
- Preflight / done / 2026-12-05T13:14:35Z
- Record-Write / done / 2026-12-05T13:14:36Z
- Drift-Baseline / skipped / 2026-12-05T13:14:37Z
- Drift-Await / skipped / 2026-12-05T13:14:37Z
- Drift-Expect / skipped / 2026-12-05T13:14:37Z
- Darn-Write / done / 2026-12-05T13:20:16Z
- Drift-Verify / skipped / 2026-12-05T13:20:17Z
- Code-Bouncer / stuck / 2026-12-05T13:20:41Z / routed to Code-Burler-Review
- Code-Burler-Review / stuck / 2026-12-05T13:24:18Z / routed to Code-Burler-Fix
- Code-Burler-Fix / stuck / 2026-12-05T13:26:51Z / routed to Code-Bouncer
- Code-Bouncer / awaiting / 2026-12-05T13:27:15Z
- Code-Bouncer / done / 2026-12-05T13:28:50Z
- Drift-Recheck / skipped / 2026-12-05T13:28:51Z
- Describe / done / 2026-12-05T13:29:55Z
- PR-Review / done / 2026-12-05T13:29:56Z
- Finalize / stuck / 2026-12-05T13:29:59Z
