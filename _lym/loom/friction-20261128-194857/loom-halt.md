loom halted blocked at Parent-Align

```
landing stop: the remote ref origin/fabric-core-push-origin moved during the fixer session of Parent-Align to d8a599bb7fb278576ccef1eb826d972727105c9f, which holds commits the task head 98be3b800e4fdcd29384017ac16c155bf587cb43 the session started from lacks; session: claude session 0418b4f8-9224-4e85-b76b-4b72abe55285; way forward: check the commits 98be3b800e4fdcd29384017ac16c155bf587cb43..d8a599bb7fb278576ccef1eb826d972727105c9f are the task's, then `lym loom resume`
```

producer: Parent-Align
state: blocked
anomaly: escalation-to-human
history_entries: 21
trace_file: /home/knatte/Code/loomyard-LYMHUB/fabric-core-push-origin/.lym/logs/trace-20261128T182949Z-8cfd4bc52e0fd1ea-3708964.log

history:
- Preflight / done / 2026-11-28T12:01:58Z
- Motif / skipped / 2026-11-28T12:02:00Z
- Drift-Baseline / skipped / 2026-11-28T12:02:00Z
- Parts-Write / skipped / 2026-11-28T12:02:00Z
- Parts-Plan-Write / skipped / 2026-11-28T12:02:00Z
- Plan-Write / done / 2026-11-28T12:45:07Z
- Plan-Bouncer / stuck / 2026-11-28T12:46:04Z / routed to Plan-Burler-Review
- Plan-Burler-Review / stuck / 2026-11-28T13:08:44Z / routed to Plan-Burler-Fix
- Plan-Burler-Fix / stuck / 2026-11-28T13:29:05Z / routed to Plan-Bouncer
- Plan-Bouncer / stuck / 2026-11-28T13:29:42Z / routed to Plan-Burler-Review
- Plan-Burler-Review / stuck / 2026-11-28T13:56:21Z / routed to Plan-Burler-Fix
- Plan-Burler-Fix / stuck / 2026-11-28T14:39:54Z / routed to Plan-Bouncer
- Plan-Bouncer / stuck / 2026-11-28T14:40:27Z / routed to Plan-Burler-Review
- Plan-Burler-Review / stuck / 2026-11-28T15:20:41Z / routed to Plan-Burler-Fix
- Plan-Burler-Fix / stuck / 2026-11-28T16:05:54Z / routed to Plan-Bouncer
- Plan-Bouncer / awaiting / 2026-11-28T16:06:53Z
- Plan-Bouncer / done / 2026-11-28T16:08:47Z
- Drift-Await / skipped / 2026-11-28T16:08:48Z
- Drift-Expect / skipped / 2026-11-28T16:08:48Z
- Webster / done / 2026-11-28T18:29:48Z
- Parent-Align / stuck / 2026-11-28T18:51:11Z
