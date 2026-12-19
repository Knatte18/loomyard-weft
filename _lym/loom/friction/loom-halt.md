loom halted failed at Weave

```
loop-exited: loop a8fd7f3d8de72ad3 ended without an envelope; its output is in /home/knatte/Code/loomyard-LYMHUB/test-cut-board-creel-slack/.lym/shed/test-cut-board-creel-slack/steps/loop.log; step Drift-Await was in flight under trace 450136f8755635b3, and the status file now reads Weave; loop exit: not recorded, since no process marked the loop's exit, and the machine has booted since the loop started, so a stop of the machine likely ended it; stopped shuttle runs: ly:test-cut-board-creel-slack:weaver
status error: shedverbs: step Weave interrupted (loop-exited); way forward: read loop.trace_copy and loop.stderr_path, apply the interrupted rule under loop.interrupt_policy, then re-run lym shed step test-cut-board-creel-slack --until-stop
```

producer: Weave
state: failed
anomaly: interrupted-stop
history_entries: 29
trace_file: /home/knatte/Code/loomyard-LYMHUB/test-cut-board-creel-slack/.lym/logs/trace-20261219T160540Z-450136f8755635b3-2049308.log

history:
- Motif / done / 2026-12-19T14:23:06Z
- Discussion-Write / done / 2026-12-19T14:33:31Z
- Discussion-Bouncer / stuck / 2026-12-19T14:33:58Z / routed to Discussion-Burler-Review
- Discussion-Burler-Review / stuck / 2026-12-19T14:42:53Z / routed to Discussion-Burler-Fix
- Discussion-Burler-Fix / stuck / 2026-12-19T14:48:55Z / routed to Discussion-Bouncer
- Discussion-Bouncer / stuck / 2026-12-19T14:50:01Z / routed to Discussion-Burler-Review
- Discussion-Burler-Review / stuck / 2026-12-19T14:58:34Z / routed to Discussion-Burler-Fix
- Discussion-Burler-Fix / stuck / 2026-12-19T15:04:14Z / routed to Discussion-Bouncer
- Discussion-Bouncer / done / 2026-12-19T15:05:30Z
- Arras / done / 2026-12-19T15:05:34Z
- Preflight / done / 2026-12-19T15:05:37Z
- Record-Seed / done / 2026-12-19T15:05:40Z
- Ahead-Check / done / 2026-12-19T15:05:43Z
- Ahead-Await / done / 2026-12-19T15:05:47Z
- Drift-Baseline / skipped / 2026-12-19T15:05:52Z
- Parts-Write / skipped / 2026-12-19T15:06:02Z
- Parts-Plan-Write / skipped / 2026-12-19T15:06:07Z
- Plan-Write / done / 2026-12-19T15:28:51Z
- Plan-Bouncer / stuck / 2026-12-19T15:29:48Z / routed to Plan-Burler-Review
- Plan-Burler-Review / stuck / 2026-12-19T15:44:10Z / routed to Plan-Burler-Fix
- Plan-Burler-Fix / stuck / 2026-12-19T15:54:52Z / routed to Plan-Bouncer
- Plan-Bouncer / awaiting / 2026-12-19T15:55:36Z
- Plan-Bouncer / stuck / 2026-12-19T15:56:09Z / routed to Plan-Burler-Review
- Plan-Burler-Review / stuck / 2026-12-19T16:02:30Z / routed to Plan-Burler-Fix
- Plan-Burler-Fix / stuck / 2026-12-19T16:04:11Z / routed to Plan-Bouncer
- Plan-Bouncer / done / 2026-12-19T16:05:14Z
- Dependency-Await / done / 2026-12-19T16:05:37Z
- Drift-Await / skipped / 2026-12-19T16:05:40Z
- Drift-Expect / skipped / 2026-12-19T16:05:43Z
