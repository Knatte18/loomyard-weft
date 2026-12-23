loom halted failed at Weave

```
weaver: build skew: batch 11-wsl-status-feed stopped: weaver: batch prompt edit directive: editdirective: stencilstore: stencil "engine/claude/edit-directive" was written by lym build 03e5f4b2dc871e59430859f38b506957ffcb18b3, which is newer than the running build 4d360175e9ad3973e6063786b6b869e8bbd053b6, and this process may not render it; way forward: restart the run's driver on the current lym binary, and update that binary first if it is older than the board
```

producer: Weave
state: failed
anomaly: build-skew
history_entries: 18
trace_file: /home/knatte/Code/loomyard-LYMHUB/peer-join-and-roles/.lym/logs/trace-20261223T173910Z-9705befd6f6360c6-3067650.log

history:
- Preflight / done / 2026-12-23T16:45:33Z
- Record-Seed / done / 2026-12-23T16:45:35Z
- Ahead-Check / done / 2026-12-23T16:45:38Z
- Ahead-Await / done / 2026-12-23T16:45:43Z
- Drift-Baseline / skipped / 2026-12-23T16:45:46Z
- Parts-Write / skipped / 2026-12-23T16:45:48Z
- Parts-Plan-Write / skipped / 2026-12-23T16:45:51Z
- Plan-Write / done / 2026-12-23T17:12:07Z
- Plan-Bouncer / stuck / 2026-12-23T17:12:52Z / routed to Plan-Burler-Review
- Plan-Burler-Review / stuck / 2026-12-23T17:24:57Z / routed to Plan-Burler-Fix
- Plan-Burler-Fix / stuck / 2026-12-23T17:32:10Z / routed to Plan-Bouncer
- Plan-Bouncer / stuck / 2026-12-23T17:32:45Z / routed to Plan-Burler-Review
- Plan-Burler-Review / stuck / 2026-12-23T17:38:18Z / routed to Plan-Burler-Fix
- Plan-Burler-Fix / stuck / 2026-12-23T17:38:34Z / routed to Plan-Bouncer
- Plan-Bouncer / done / 2026-12-23T17:38:57Z
- Dependency-Await / done / 2026-12-23T17:39:09Z
- Drift-Await / skipped / 2026-12-23T17:39:10Z
- Drift-Expect / skipped / 2026-12-23T17:39:11Z
