loom halted failed at Weave

```
loop-exited: loop b350dd2ee5401ad9 ended without an envelope; its output is in /home/knatte/Code/loomyard-LYMHUB/test-cut-reed/.lym/shed/test-cut-reed/steps/loop.log; step Drift-Await was in flight under trace 0d76d2c63f29d717, and the status file now reads Weave; loop exit: not recorded, since no process marked the loop's exit, and the machine has booted since the loop started, so a stop of the machine likely ended it; stopped shuttle runs: ly:test-cut-reed:weaver
status error: shedverbs: step Weave interrupted (loop-exited); way forward: read loop.trace_copy and loop.stderr_path, apply the interrupted rule under loop.interrupt_policy, then re-run lym shed step test-cut-reed --until-stop
```

producer: Weave
state: failed
anomaly: interrupted-stop
history_entries: 30
trace_file: /home/knatte/Code/loomyard-LYMHUB/test-cut-reed/.lym/logs/trace-20261219T155837Z-0d76d2c63f29d717-1936366.log

history:
- Motif / done / 2026-12-19T14:22:55Z
- Discussion-Write / done / 2026-12-19T14:31:58Z
- Discussion-Bouncer / stuck / 2026-12-19T14:32:30Z / routed to Discussion-Burler-Review
- Discussion-Burler-Review / stuck / 2026-12-19T14:40:00Z / routed to Discussion-Burler-Fix
- Discussion-Burler-Fix / stuck / 2026-12-19T14:47:17Z / routed to Discussion-Bouncer
- Discussion-Bouncer / stuck / 2026-12-19T14:48:37Z / routed to Discussion-Burler-Review
- Discussion-Burler-Review / stuck / 2026-12-19T14:59:29Z / routed to Discussion-Burler-Fix
- Discussion-Burler-Fix / stuck / 2026-12-19T15:03:21Z / routed to Discussion-Bouncer
- Discussion-Bouncer / awaiting / 2026-12-19T15:04:38Z
- Discussion-Bouncer / done / 2026-12-19T15:05:32Z
- Arras / done / 2026-12-19T15:05:35Z
- Preflight / done / 2026-12-19T15:05:39Z
- Record-Seed / done / 2026-12-19T15:05:42Z
- Ahead-Check / done / 2026-12-19T15:05:45Z
- Ahead-Await / done / 2026-12-19T15:05:50Z
- Drift-Baseline / skipped / 2026-12-19T15:06:01Z
- Parts-Write / skipped / 2026-12-19T15:06:04Z
- Parts-Plan-Write / skipped / 2026-12-19T15:06:10Z
- Plan-Write / done / 2026-12-19T15:27:25Z
- Plan-Bouncer / stuck / 2026-12-19T15:28:20Z / routed to Plan-Burler-Review
- Plan-Burler-Review / stuck / 2026-12-19T15:38:53Z / routed to Plan-Burler-Fix
- Plan-Burler-Fix / stuck / 2026-12-19T15:45:57Z / routed to Plan-Bouncer
- Plan-Bouncer / stuck / 2026-12-19T15:47:32Z / routed to Plan-Burler-Review
- Plan-Burler-Review / stuck / 2026-12-19T15:51:54Z / routed to Plan-Burler-Fix
- Plan-Burler-Fix / stuck / 2026-12-19T15:56:13Z / routed to Plan-Bouncer
- Plan-Bouncer / awaiting / 2026-12-19T15:57:08Z
- Plan-Bouncer / done / 2026-12-19T15:58:19Z
- Dependency-Await / done / 2026-12-19T15:58:36Z
- Drift-Await / skipped / 2026-12-19T15:58:38Z
- Drift-Expect / skipped / 2026-12-19T15:58:40Z
