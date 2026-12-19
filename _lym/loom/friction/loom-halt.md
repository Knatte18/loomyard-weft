loom halted failed at Weave

```
loop-exited: loop fd510a789f8c093e ended without an envelope; its output is in /home/knatte/Code/loomyard-LYMHUB/test-cut-shuttle/.lym/shed/test-cut-shuttle/steps/loop.log; step Drift-Await was in flight under trace c943e74130e8cf96, and the status file now reads Weave; loop exit: not recorded, since no process marked the loop's exit, and the machine has booted since the loop started, so a stop of the machine likely ended it; step stderr: time=2026-12-19T17:42:20.495+01:00 level=WARN msg="shuttle: session state disagrees" trace=c943e74130e8cf96 strandGUID=9414a551535581e78e8472824ce8f14e loop=running state=idle-stalled cause=interrupt stands=loop; stopped shuttle runs: ly:test-cut-shuttle:weaver
status error: shedverbs: step Weave interrupted (loop-exited); way forward: read loop.trace_copy and loop.stderr_path, apply the interrupted rule under loop.interrupt_policy, then re-run lym shed step test-cut-shuttle --until-stop
```

producer: Weave
state: failed
anomaly: interrupted-stop
history_entries: 29
trace_file: /home/knatte/Code/loomyard-LYMHUB/test-cut-shuttle/.lym/logs/trace-20261219T154546Z-c943e74130e8cf96-1581440.log

history:
- Motif / done / 2026-12-19T14:21:04Z
- Discussion-Write / done / 2026-12-19T14:30:04Z
- Discussion-Bouncer / stuck / 2026-12-19T14:30:37Z / routed to Discussion-Burler-Review
- Discussion-Burler-Review / stuck / 2026-12-19T14:37:35Z / routed to Discussion-Burler-Fix
- Discussion-Burler-Fix / stuck / 2026-12-19T14:45:16Z / routed to Discussion-Bouncer
- Discussion-Bouncer / stuck / 2026-12-19T14:46:41Z / routed to Discussion-Burler-Review
- Discussion-Burler-Review / stuck / 2026-12-19T14:53:34Z / routed to Discussion-Burler-Fix
- Discussion-Burler-Fix / stuck / 2026-12-19T14:56:02Z / routed to Discussion-Bouncer
- Discussion-Bouncer / awaiting / 2026-12-19T14:56:31Z
- Discussion-Bouncer / done / 2026-12-19T14:57:52Z
- Arras / done / 2026-12-19T14:58:01Z
- Preflight / done / 2026-12-19T14:58:10Z
- Record-Seed / done / 2026-12-19T14:58:17Z
- Ahead-Check / done / 2026-12-19T14:58:22Z
- Ahead-Await / done / 2026-12-19T14:58:26Z
- Drift-Baseline / skipped / 2026-12-19T14:58:32Z
- Parts-Write / skipped / 2026-12-19T14:58:34Z
- Parts-Plan-Write / skipped / 2026-12-19T14:58:40Z
- Plan-Write / done / 2026-12-19T15:19:24Z
- Plan-Bouncer / stuck / 2026-12-19T15:19:51Z / routed to Plan-Burler-Review
- Plan-Burler-Review / stuck / 2026-12-19T15:28:03Z / routed to Plan-Burler-Fix
- Plan-Burler-Fix / stuck / 2026-12-19T15:31:15Z / routed to Plan-Bouncer
- Plan-Bouncer / stuck / 2026-12-19T15:31:39Z / routed to Plan-Burler-Review
- Plan-Burler-Review / stuck / 2026-12-19T15:39:39Z / routed to Plan-Burler-Fix
- Plan-Burler-Fix / stuck / 2026-12-19T15:44:34Z / routed to Plan-Bouncer
- Plan-Bouncer / done / 2026-12-19T15:45:33Z
- Dependency-Await / done / 2026-12-19T15:45:44Z
- Drift-Await / skipped / 2026-12-19T15:45:46Z
- Drift-Expect / skipped / 2026-12-19T15:45:48Z
