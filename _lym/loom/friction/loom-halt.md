loom halted blocked at Parent-Align

```
landing stop: the remote ref origin/landing-queue-batch moved during the fixer session of Parent-Align to 8f9d51c6f4c56a163742771e7b36bd7914927ddb, which holds commits the task head 78b6c01688c1929bebb723dd84ba994b70191d34 the session started from lacks; session: claude session faba51be-86ab-4ccd-962c-340fb4ee14f5; way forward: check the commits 78b6c01688c1929bebb723dd84ba994b70191d34..8f9d51c6f4c56a163742771e7b36bd7914927ddb are the task's, then `lym loom resume`
```

producer: Parent-Align
state: blocked
anomaly: escalation-to-human
history_entries: 21
trace_file: /home/knatte/Code/loomyard-LYMHUB/landing-queue-batch/.lym/logs/trace-20261128T193915Z-9309cfb2151e0a6c-776011.log

history:
- Preflight / done / 2026-11-28T15:37:05Z
- Motif / skipped / 2026-11-28T15:37:06Z
- Drift-Baseline / skipped / 2026-11-28T15:37:06Z
- Parts-Write / skipped / 2026-11-28T15:37:06Z
- Parts-Plan-Write / skipped / 2026-11-28T15:37:07Z
- Plan-Write / done / 2026-11-28T16:17:47Z
- Plan-Bouncer / stuck / 2026-11-28T16:18:36Z / routed to Plan-Burler-Review
- Plan-Burler-Review / stuck / 2026-11-28T16:45:28Z / routed to Plan-Burler-Fix
- Plan-Burler-Fix / stuck / 2026-11-28T17:07:05Z / routed to Plan-Bouncer
- Plan-Bouncer / stuck / 2026-11-28T17:07:48Z / routed to Plan-Burler-Review
- Plan-Burler-Review / stuck / 2026-11-28T17:22:45Z / routed to Plan-Burler-Fix
- Plan-Burler-Fix / stuck / 2026-11-28T17:37:13Z / routed to Plan-Bouncer
- Plan-Bouncer / stuck / 2026-11-28T17:37:49Z / routed to Plan-Burler-Review
- Plan-Burler-Review / stuck / 2026-11-28T17:50:40Z / routed to Plan-Burler-Fix
- Plan-Burler-Fix / stuck / 2026-11-28T18:08:47Z / routed to Plan-Bouncer
- Plan-Bouncer / awaiting / 2026-11-28T18:09:21Z
- Plan-Bouncer / done / 2026-11-28T18:11:52Z
- Drift-Await / skipped / 2026-11-28T18:11:53Z
- Drift-Expect / skipped / 2026-11-28T18:11:53Z
- Webster / done / 2026-11-28T19:39:15Z
- Parent-Align / stuck / 2026-11-28T19:46:05Z
