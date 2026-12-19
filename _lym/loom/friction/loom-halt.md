loom halted failed at Weave

```
loop-exited: loop 2c787338bc46c2c2 ended without an envelope; its output is in /home/knatte/Code/loomyard-LYMHUB/test-cut-loom-plan/.lym/shed/test-cut-loom-plan/steps/loop.log; step Drift-Await was in flight under trace 6e1bcced44213c3a, and the status file now reads Weave; loop exit: not recorded, since no process marked the loop's exit, and the machine has booted since the loop started, so a stop of the machine likely ended it; stopped shuttle runs: ly:test-cut-loom-plan:weaver
status error: shedverbs: step Weave interrupted (loop-exited); way forward: read loop.trace_copy and loop.stderr_path, apply the interrupted rule under loop.interrupt_policy, then re-run lym shed step test-cut-loom-plan --until-stop
```

producer: Weave
state: failed
anomaly: interrupted-stop
history_entries: 29
trace_file: /home/knatte/Code/loomyard-LYMHUB/test-cut-loom-plan/.lym/logs/trace-20261219T160636Z-6e1bcced44213c3a-2058906.log

history:
- Motif / done / 2026-12-19T14:34:44Z
- Discussion-Write / done / 2026-12-19T14:43:07Z
- Discussion-Bouncer / stuck / 2026-12-19T14:43:34Z / routed to Discussion-Burler-Review
- Discussion-Burler-Review / stuck / 2026-12-19T14:49:36Z / routed to Discussion-Burler-Fix
- Discussion-Burler-Fix / stuck / 2026-12-19T14:55:24Z / routed to Discussion-Bouncer
- Discussion-Bouncer / stuck / 2026-12-19T14:56:39Z / routed to Discussion-Burler-Review
- Discussion-Burler-Review / stuck / 2026-12-19T15:05:49Z / routed to Discussion-Burler-Fix
- Discussion-Burler-Fix / stuck / 2026-12-19T15:11:51Z / routed to Discussion-Bouncer
- Discussion-Bouncer / awaiting / 2026-12-19T15:13:01Z
- Discussion-Bouncer / done / 2026-12-19T15:14:31Z
- Arras / done / 2026-12-19T15:14:33Z
- Preflight / done / 2026-12-19T15:14:35Z
- Record-Seed / done / 2026-12-19T15:14:37Z
- Ahead-Check / done / 2026-12-19T15:14:40Z
- Ahead-Await / done / 2026-12-19T15:14:42Z
- Drift-Baseline / skipped / 2026-12-19T15:14:45Z
- Parts-Write / skipped / 2026-12-19T15:14:48Z
- Parts-Plan-Write / skipped / 2026-12-19T15:14:49Z
- Plan-Write / done / 2026-12-19T15:44:33Z
- Plan-Bouncer / stuck / 2026-12-19T15:45:12Z / routed to Plan-Burler-Review
- Plan-Burler-Review / stuck / 2026-12-19T15:52:55Z / routed to Plan-Burler-Fix
- Plan-Burler-Fix / stuck / 2026-12-19T15:57:29Z / routed to Plan-Bouncer
- Plan-Bouncer / stuck / 2026-12-19T15:58:23Z / routed to Plan-Burler-Review
- Plan-Burler-Review / stuck / 2026-12-19T16:02:57Z / routed to Plan-Burler-Fix
- Plan-Burler-Fix / stuck / 2026-12-19T16:05:28Z / routed to Plan-Bouncer
- Plan-Bouncer / done / 2026-12-19T16:06:20Z
- Dependency-Await / done / 2026-12-19T16:06:32Z
- Drift-Await / skipped / 2026-12-19T16:06:37Z
- Drift-Expect / skipped / 2026-12-19T16:06:44Z
