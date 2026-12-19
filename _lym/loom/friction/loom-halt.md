loom halted failed at Weave

```
loop-exited: loop 64ff0a0fd6c98f90 ended without an envelope; its output is in /home/knatte/Code/loomyard-LYMHUB/test-cut-dobby-batten/.lym/shed/test-cut-dobby-batten/steps/loop.log; step Drift-Await was in flight under trace cb7ddb9e854d18d7, and the status file now reads Weave; loop exit: not recorded, since no process marked the loop's exit, and the machine has booted since the loop started, so a stop of the machine likely ended it; step stderr: time=2026-12-19T17:19:09.845+01:00 level=WARN msg="heddle: the file entries cannot be read, so the session launches with its passages and the launch manifest lists no heddle file entry; way forward: inspect the store with `lym heddle list`" trace=cb7ddb9e854d18d7 error="the Bolt checkout stayed locked for 30s, so heddle.json was not read; way forward: run `lym heddle render` again"; stopped shuttle runs: ly:test-cut-dobby-batten:weaver
status error: shedverbs: step Weave interrupted (loop-exited); way forward: read loop.trace_copy and loop.stderr_path, apply the interrupted rule under loop.interrupt_policy, then re-run lym shed step test-cut-dobby-batten --until-stop
```

producer: Weave
state: failed
anomaly: interrupted-stop
history_entries: 28
trace_file: /home/knatte/Code/loomyard-LYMHUB/test-cut-dobby-batten/.lym/logs/trace-20261219T160020Z-cb7ddb9e854d18d7-1961373.log

history:
- Motif / done / 2026-12-19T14:24:04Z
- Discussion-Write / done / 2026-12-19T14:32:51Z
- Discussion-Bouncer / stuck / 2026-12-19T14:33:18Z / routed to Discussion-Burler-Review
- Discussion-Burler-Review / stuck / 2026-12-19T14:40:31Z / routed to Discussion-Burler-Fix
- Discussion-Burler-Fix / stuck / 2026-12-19T14:46:20Z / routed to Discussion-Bouncer
- Discussion-Bouncer / stuck / 2026-12-19T14:47:19Z / routed to Discussion-Burler-Review
- Discussion-Burler-Review / stuck / 2026-12-19T14:53:17Z / routed to Discussion-Burler-Fix
- Discussion-Burler-Fix / stuck / 2026-12-19T14:56:18Z / routed to Discussion-Bouncer
- Discussion-Bouncer / done / 2026-12-19T14:57:08Z
- Arras / done / 2026-12-19T14:57:10Z
- Preflight / done / 2026-12-19T14:57:13Z
- Record-Seed / done / 2026-12-19T14:57:16Z
- Ahead-Check / done / 2026-12-19T14:57:20Z
- Ahead-Await / done / 2026-12-19T14:57:23Z
- Drift-Baseline / skipped / 2026-12-19T14:57:27Z
- Parts-Write / skipped / 2026-12-19T14:57:30Z
- Parts-Plan-Write / skipped / 2026-12-19T14:57:33Z
- Plan-Write / done / 2026-12-19T15:24:49Z
- Plan-Bouncer / stuck / 2026-12-19T15:26:04Z / routed to Plan-Burler-Review
- Plan-Burler-Review / stuck / 2026-12-19T15:39:04Z / routed to Plan-Burler-Fix
- Plan-Burler-Fix / stuck / 2026-12-19T15:47:32Z / routed to Plan-Bouncer
- Plan-Bouncer / stuck / 2026-12-19T15:49:26Z / routed to Plan-Burler-Review
- Plan-Burler-Review / stuck / 2026-12-19T15:55:50Z / routed to Plan-Burler-Fix
- Plan-Burler-Fix / stuck / 2026-12-19T15:58:58Z / routed to Plan-Bouncer
- Plan-Bouncer / done / 2026-12-19T16:00:08Z
- Dependency-Await / done / 2026-12-19T16:00:18Z
- Drift-Await / skipped / 2026-12-19T16:00:20Z
- Drift-Expect / skipped / 2026-12-19T16:00:22Z
