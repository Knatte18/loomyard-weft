loom halted failed at Weave

```
loop-exited: loop f7bd0f6dd6938c1e ended without an envelope; its output is in /home/knatte/Code/loomyard-LYMHUB/test-cut-gate-report/.lym/shed/test-cut-gate-report/steps/loop.log; step Drift-Await was in flight under trace 6855bc88dee9b95e, and the status file now reads Weave; loop exit: not recorded, since no process marked the loop's exit, and the machine has booted since the loop started, so a stop of the machine likely ended it; stopped shuttle runs: ly:test-cut-gate-report:weaver
status error: shedverbs: step Weave interrupted (loop-exited); way forward: read loop.trace_copy and loop.stderr_path, apply the interrupted rule under loop.interrupt_policy, then re-run lym shed step test-cut-gate-report --until-stop
```

producer: Weave
state: failed
anomaly: interrupted-stop
history_entries: 30
trace_file: /home/knatte/Code/loomyard-LYMHUB/test-cut-gate-report/.lym/logs/trace-20261219T172931Z-6855bc88dee9b95e-3518190.log

history:
- Motif / done / 2026-12-19T15:42:05Z
- Discussion-Write / done / 2026-12-19T15:49:55Z
- Discussion-Bouncer / stuck / 2026-12-19T15:50:32Z / routed to Discussion-Burler-Review
- Discussion-Burler-Review / stuck / 2026-12-19T15:58:24Z / routed to Discussion-Burler-Fix
- Discussion-Burler-Fix / stuck / 2026-12-19T16:03:08Z / routed to Discussion-Bouncer
- Discussion-Bouncer / awaiting / 2026-12-19T16:04:06Z
- Discussion-Bouncer / stuck / 2026-12-19T16:05:28Z / routed to Discussion-Burler-Review
- Discussion-Burler-Review / stuck / 2026-12-19T16:12:41Z / routed to Discussion-Burler-Fix
- Discussion-Burler-Fix / stuck / 2026-12-19T16:15:45Z / routed to Discussion-Bouncer
- Discussion-Bouncer / awaiting / 2026-12-19T16:16:32Z
- Discussion-Bouncer / done / 2026-12-19T16:18:03Z
- Arras / done / 2026-12-19T16:18:09Z
- Preflight / done / 2026-12-19T16:18:17Z
- Record-Seed / done / 2026-12-19T16:18:21Z
- Ahead-Check / done / 2026-12-19T16:18:30Z
- Ahead-Await / done / 2026-12-19T16:18:35Z
- Drift-Baseline / skipped / 2026-12-19T16:18:44Z
- Parts-Write / skipped / 2026-12-19T16:18:49Z
- Parts-Plan-Write / skipped / 2026-12-19T16:19:07Z
- Plan-Write / done / 2026-12-19T17:04:27Z
- Plan-Bouncer / stuck / 2026-12-19T17:05:15Z / routed to Plan-Burler-Review
- Plan-Burler-Review / stuck / 2026-12-19T17:14:32Z / routed to Plan-Burler-Fix
- Plan-Burler-Fix / stuck / 2026-12-19T17:20:27Z / routed to Plan-Bouncer
- Plan-Bouncer / stuck / 2026-12-19T17:20:59Z / routed to Plan-Burler-Review
- Plan-Burler-Review / stuck / 2026-12-19T17:26:03Z / routed to Plan-Burler-Fix
- Plan-Burler-Fix / stuck / 2026-12-19T17:28:02Z / routed to Plan-Bouncer
- Plan-Bouncer / done / 2026-12-19T17:28:50Z
- Dependency-Await / done / 2026-12-19T17:29:28Z
- Drift-Await / skipped / 2026-12-19T17:29:31Z
- Drift-Expect / skipped / 2026-12-19T17:29:34Z
