loom halted failed at Weave

```
weaver: build skew: batch 07-codex-agent-cache-root stopped: weaver: read the batch template: stencilstore: stencil "loom-fragment-test-economy" was written by lym build ee855466727454189d0bdca911ba1ac9c4546f6d, which is newer than the running build ffbdc9460d93841e1945c56361317252e236e5a4, and this process may not render it; way forward: restart the run's driver on the current lym binary, and update that binary first if it is older than the board
```

producer: Weave
state: failed
anomaly: build-skew
history_entries: 26
trace_file: /home/knatte/Code/loomyard-LYMHUB/tent-policy-agent-cache/.lym/logs/trace-20261219T145605Z-ab942cfe1651791c-624347.log

history:
- Preflight / done / 2026-12-19T13:44:43Z
- Record-Seed / done / 2026-12-19T13:44:45Z
- Ahead-Check / done / 2026-12-19T13:44:47Z
- Ahead-Await / done / 2026-12-19T13:44:49Z
- Drift-Baseline / skipped / 2026-12-19T13:44:51Z
- Parts-Write / skipped / 2026-12-19T13:44:53Z
- Parts-Plan-Write / skipped / 2026-12-19T13:44:56Z
- Plan-Write / done / 2026-12-19T14:09:28Z
- Plan-Bouncer / stuck / 2026-12-19T14:10:00Z / routed to Plan-Burler-Review
- Plan-Burler-Review / stuck / 2026-12-19T14:28:00Z / routed to Plan-Burler-Fix
- Plan-Burler-Fix / stuck / 2026-12-19T14:32:43Z / routed to Plan-Bouncer
- Plan-Bouncer / stuck / 2026-12-19T14:33:15Z / routed to Plan-Burler-Review
- Plan-Burler-Review / stuck / 2026-12-19T14:43:11Z / routed to Plan-Burler-Fix
- Plan-Burler-Fix / stuck / 2026-12-19T14:43:21Z / routed to Plan-Bouncer
- Plan-Bouncer / awaiting / 2026-12-19T14:43:55Z
- Plan-Bouncer / stuck / 2026-12-19T14:44:48Z / routed to Plan-Burler-Review
- Plan-Burler-Review / stuck / 2026-12-19T14:48:46Z / routed to Plan-Burler-Fix
- Plan-Burler-Fix / stuck / 2026-12-19T14:48:56Z / routed to Plan-Bouncer
- Plan-Bouncer / awaiting / 2026-12-19T14:49:44Z
- Plan-Bouncer / stuck / 2026-12-19T14:50:58Z / routed to Plan-Burler-Review
- Plan-Burler-Review / stuck / 2026-12-19T14:53:09Z / routed to Plan-Burler-Fix
- Plan-Burler-Fix / stuck / 2026-12-19T14:55:01Z / routed to Plan-Bouncer
- Plan-Bouncer / done / 2026-12-19T14:55:51Z
- Dependency-Await / done / 2026-12-19T14:56:04Z
- Drift-Await / skipped / 2026-12-19T14:56:06Z
- Drift-Expect / skipped / 2026-12-19T14:56:08Z
