loom halted failed at Weave

```
loop-exited: loop fec1f0f1e82b0c90 ended without an envelope; its output is in /home/knatte/Code/loomyard-LYMHUB/test-cut-webster/.lym/shed/test-cut-webster/steps/loop.log; step Drift-Await was in flight under trace 00342949cee75aa7, and the status file now reads Weave; loop exit: not recorded, since no process marked the loop's exit, and the machine has booted since the loop started, so a stop of the machine likely ended it; stopped shuttle runs: ly:test-cut-webster:weaver
status error: shedverbs: step Weave interrupted (loop-exited); way forward: read loop.trace_copy and loop.stderr_path, apply the interrupted rule under loop.interrupt_policy, then re-run lym shed step test-cut-webster --until-stop
```

producer: Weave
state: failed
anomaly: interrupted-stop
history_entries: 34
trace_file: /home/knatte/Code/loomyard-LYMHUB/test-cut-webster/.lym/logs/trace-20261219T160301Z-00342949cee75aa7-2010769.log

history:
- Motif / done / 2026-12-19T14:22:23Z
- Discussion-Write / done / 2026-12-19T14:30:18Z
- Discussion-Bouncer / stuck / 2026-12-19T14:30:47Z / routed to Discussion-Burler-Review
- Discussion-Burler-Review / stuck / 2026-12-19T14:38:58Z / routed to Discussion-Burler-Fix
- Discussion-Burler-Fix / stuck / 2026-12-19T14:43:00Z / routed to Discussion-Bouncer
- Discussion-Bouncer / awaiting / 2026-12-19T14:43:50Z
- Discussion-Bouncer / stuck / 2026-12-19T14:44:42Z / routed to Discussion-Burler-Review
- Discussion-Burler-Review / stuck / 2026-12-19T14:52:02Z / routed to Discussion-Burler-Fix
- Discussion-Burler-Fix / stuck / 2026-12-19T14:55:45Z / routed to Discussion-Bouncer
- Discussion-Bouncer / awaiting / 2026-12-19T14:57:04Z
- Discussion-Bouncer / stuck / 2026-12-19T14:59:06Z / routed to Discussion-Burler-Review
- Discussion-Burler-Review / stuck / 2026-12-19T15:03:43Z / routed to Discussion-Burler-Fix
- Discussion-Burler-Fix / stuck / 2026-12-19T15:08:32Z / routed to Discussion-Bouncer
- Discussion-Bouncer / done / 2026-12-19T15:09:57Z
- Arras / done / 2026-12-19T15:10:28Z
- Preflight / done / 2026-12-19T15:10:32Z
- Record-Seed / done / 2026-12-19T15:10:38Z
- Ahead-Check / done / 2026-12-19T15:10:42Z
- Ahead-Await / done / 2026-12-19T15:10:47Z
- Drift-Baseline / skipped / 2026-12-19T15:10:51Z
- Parts-Write / skipped / 2026-12-19T15:10:53Z
- Parts-Plan-Write / skipped / 2026-12-19T15:11:02Z
- Plan-Write / done / 2026-12-19T15:39:07Z
- Plan-Bouncer / stuck / 2026-12-19T15:41:18Z / routed to Plan-Burler-Review
- Plan-Burler-Review / stuck / 2026-12-19T15:51:44Z / routed to Plan-Burler-Fix
- Plan-Burler-Fix / stuck / 2026-12-19T15:57:07Z / routed to Plan-Bouncer
- Plan-Bouncer / awaiting / 2026-12-19T15:58:14Z
- Plan-Bouncer / stuck / 2026-12-19T15:59:01Z / routed to Plan-Burler-Review
- Plan-Burler-Review / stuck / 2026-12-19T16:02:11Z / routed to Plan-Burler-Fix
- Plan-Burler-Fix / stuck / 2026-12-19T16:02:22Z / routed to Plan-Bouncer
- Plan-Bouncer / done / 2026-12-19T16:02:46Z
- Dependency-Await / done / 2026-12-19T16:02:57Z
- Drift-Await / skipped / 2026-12-19T16:03:02Z
- Drift-Expect / skipped / 2026-12-19T16:03:06Z
