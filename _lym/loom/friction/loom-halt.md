loom halted failed at Weave

```
loop-exited: loop b96f4241cb67042d ended without an envelope; its output is in /home/knatte/Code/loomyard-LYMHUB/test-cut-cli-misc/.lym/shed/test-cut-cli-misc/steps/loop.log; step Drift-Await was in flight under trace 2b5a3284da4e7c44, and the status file now reads Weave; loop exit: not recorded, since no process marked the loop's exit, and the machine has booted since the loop started, so a stop of the machine likely ended it; stopped shuttle runs: ly:test-cut-cli-misc:weaver
status error: shedverbs: step Weave interrupted (loop-exited); way forward: read loop.trace_copy and loop.stderr_path, apply the interrupted rule under loop.interrupt_policy, then re-run lym shed step test-cut-cli-misc --until-stop
```

producer: Weave
state: failed
anomaly: interrupted-stop
history_entries: 29
trace_file: /home/knatte/Code/loomyard-LYMHUB/test-cut-cli-misc/.lym/logs/trace-20261219T163213Z-2b5a3284da4e7c44-2494759.log

history:
- Motif / done / 2026-12-19T14:41:08Z
- Discussion-Write / done / 2026-12-19T14:50:17Z
- Discussion-Bouncer / stuck / 2026-12-19T14:50:38Z / routed to Discussion-Burler-Review
- Discussion-Burler-Review / stuck / 2026-12-19T14:59:39Z / routed to Discussion-Burler-Fix
- Discussion-Burler-Fix / stuck / 2026-12-19T15:04:46Z / routed to Discussion-Bouncer
- Discussion-Bouncer / stuck / 2026-12-19T15:06:01Z / routed to Discussion-Burler-Review
- Discussion-Burler-Review / stuck / 2026-12-19T15:13:01Z / routed to Discussion-Burler-Fix
- Discussion-Burler-Fix / stuck / 2026-12-19T15:15:27Z / routed to Discussion-Bouncer
- Discussion-Bouncer / awaiting / 2026-12-19T15:15:59Z
- Discussion-Bouncer / done / 2026-12-19T15:17:36Z
- Arras / done / 2026-12-19T15:17:37Z
- Preflight / done / 2026-12-19T15:17:40Z
- Record-Seed / done / 2026-12-19T15:17:43Z
- Ahead-Check / done / 2026-12-19T15:17:45Z
- Ahead-Await / done / 2026-12-19T15:17:47Z
- Drift-Baseline / skipped / 2026-12-19T15:17:49Z
- Parts-Write / skipped / 2026-12-19T15:17:51Z
- Parts-Plan-Write / skipped / 2026-12-19T15:17:53Z
- Plan-Write / done / 2026-12-19T15:55:12Z
- Plan-Bouncer / stuck / 2026-12-19T15:56:20Z / routed to Plan-Burler-Review
- Plan-Burler-Review / stuck / 2026-12-19T16:10:51Z / routed to Plan-Burler-Fix
- Plan-Burler-Fix / stuck / 2026-12-19T16:21:54Z / routed to Plan-Bouncer
- Plan-Bouncer / stuck / 2026-12-19T16:24:33Z / routed to Plan-Burler-Review
- Plan-Burler-Review / stuck / 2026-12-19T16:30:07Z / routed to Plan-Burler-Fix
- Plan-Burler-Fix / stuck / 2026-12-19T16:31:26Z / routed to Plan-Bouncer
- Plan-Bouncer / done / 2026-12-19T16:31:53Z
- Dependency-Await / done / 2026-12-19T16:32:10Z
- Drift-Await / skipped / 2026-12-19T16:32:14Z
- Drift-Expect / skipped / 2026-12-19T16:32:17Z
