loom halted failed at Dependency-Await

```
loomshed: Dependency-Await: clear the plan-ahead mark: board: a held board lock deferred the push of the commit, and the board is still ahead of origin: run `lym board sync`, then re-run the verb
```

producer: Dependency-Await
state: failed
anomaly: producer-hard-failure
history_entries: 19
trace_file: /home/knatte/Code/loomyard-LYMHUB/tent-git-host-runs/.lym/logs/trace-20261213T184002Z-3bdd68ad2e32df0a-2543192.log

history:
- Preflight / done / 2026-12-13T16:59:23Z
- Record-Seed / done / 2026-12-13T16:59:23Z
- Ahead-Check / done / 2026-12-13T16:59:24Z
- Ahead-Await / done / 2026-12-13T16:59:24Z
- Drift-Baseline / skipped / 2026-12-13T16:59:25Z
- Parts-Write / skipped / 2026-12-13T16:59:25Z
- Parts-Plan-Write / skipped / 2026-12-13T16:59:25Z
- Plan-Write / done / 2026-12-13T17:26:47Z
- Plan-Bouncer / stuck / 2026-12-13T17:27:37Z / routed to Plan-Burler-Review
- Plan-Burler-Review / stuck / 2026-12-13T17:40:12Z / routed to Plan-Burler-Fix
- Plan-Burler-Fix / stuck / 2026-12-13T17:54:38Z / routed to Plan-Bouncer
- Plan-Bouncer / stuck / 2026-12-13T17:55:26Z / routed to Plan-Burler-Review
- Plan-Burler-Review / stuck / 2026-12-13T18:06:30Z / routed to Plan-Burler-Fix
- Plan-Burler-Fix / stuck / 2026-12-13T18:15:38Z / routed to Plan-Bouncer
- Plan-Bouncer / awaiting / 2026-12-13T18:17:46Z
- Plan-Bouncer / stuck / 2026-12-13T18:19:14Z / routed to Plan-Burler-Review
- Plan-Burler-Review / stuck / 2026-12-13T18:28:36Z / routed to Plan-Burler-Fix
- Plan-Burler-Fix / stuck / 2026-12-13T18:37:04Z / routed to Plan-Bouncer
- Plan-Bouncer / done / 2026-12-13T18:39:41Z
