loom halted failed at Weave

```
loop-exited: loop 2b9938a7a8cc144e ended without an envelope; its output is in /home/knatte/Code/loomyard-LYMHUB/test-cut-shed/.lym/shed/test-cut-shed/steps/loop.log; step Weave was in flight under trace fa3b6c66abe03ee3; loop exit: not recorded, since no process marked the loop's exit, and the machine has booted since the loop started, so a stop of the machine likely ended it; stopped shuttle runs: ly:test-cut-shed:weaver
status error: shedverbs: step Weave interrupted (loop-exited); way forward: read loop.trace_copy and loop.stderr_path, apply the interrupted rule under loop.interrupt_policy, then re-run lym shed step test-cut-shed --until-stop
```

producer: Weave
state: failed
anomaly: interrupted-stop
history_entries: 30
trace_file: /home/knatte/Code/loomyard-LYMHUB/test-cut-shed/.lym/logs/trace-20261219T173207Z-fa3b6c66abe03ee3-3582715.log

history:
- Motif / done / 2026-12-19T14:30:54Z
- Discussion-Write / done / 2026-12-19T14:38:29Z
- Discussion-Bouncer / stuck / 2026-12-19T14:38:54Z / routed to Discussion-Burler-Review
- Discussion-Burler-Review / stuck / 2026-12-19T14:47:18Z / routed to Discussion-Burler-Fix
- Discussion-Burler-Fix / stuck / 2026-12-19T14:50:49Z / routed to Discussion-Bouncer
- Discussion-Bouncer / stuck / 2026-12-19T14:51:40Z / routed to Discussion-Burler-Review
- Discussion-Burler-Review / stuck / 2026-12-19T14:57:52Z / routed to Discussion-Burler-Fix
- Discussion-Burler-Fix / stuck / 2026-12-19T15:01:22Z / routed to Discussion-Bouncer
- Discussion-Bouncer / awaiting / 2026-12-19T15:02:19Z
- Discussion-Bouncer / done / 2026-12-19T15:03:05Z
- Arras / done / 2026-12-19T15:03:10Z
- Preflight / done / 2026-12-19T15:03:13Z
- Record-Seed / done / 2026-12-19T15:03:15Z
- Ahead-Check / done / 2026-12-19T15:03:17Z
- Ahead-Await / done / 2026-12-19T15:03:20Z
- Drift-Baseline / skipped / 2026-12-19T15:03:22Z
- Parts-Write / skipped / 2026-12-19T15:03:27Z
- Parts-Plan-Write / skipped / 2026-12-19T15:03:31Z
- Plan-Write / done / 2026-12-19T15:35:37Z
- Plan-Bouncer / stuck / 2026-12-19T15:36:14Z / routed to Plan-Burler-Review
- Plan-Burler-Review / stuck / 2026-12-19T15:48:21Z / routed to Plan-Burler-Fix
- Plan-Burler-Fix / stuck / 2026-12-19T15:54:46Z / routed to Plan-Bouncer
- Plan-Bouncer / stuck / 2026-12-19T15:55:26Z / routed to Plan-Burler-Review
- Plan-Burler-Review / stuck / 2026-12-19T16:04:07Z / routed to Plan-Burler-Fix
- Plan-Burler-Fix / stuck / 2026-12-19T16:08:11Z / routed to Plan-Bouncer
- Plan-Bouncer / done / 2026-12-19T16:09:20Z
- Dependency-Await / done / 2026-12-19T16:09:32Z
- Drift-Await / skipped / 2026-12-19T16:09:35Z
- Drift-Expect / skipped / 2026-12-19T16:09:38Z
- Weave / stuck / 2026-12-19T17:29:07Z / repeats 1, last at 2026-12-19T17:30:47Z
