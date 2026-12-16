loom halted failed at Weave

```
loop-exited: loop 3d25d5288f2b3b63 ended without an envelope; its output is in /home/knatte/Code/loomyard-LYMHUB/peer-ssh-entry-link/.lym/shed/peer-ssh-entry-link/steps/loop.log; step Drift-Await was in flight under trace 5fa180f63c98e5fa, and the status file now reads Weave; loop exit: lym shed: loop 3d25d5288f2b3b63 received signal terminated and ends without an envelope | lym shed: loop 3d25d5288f2b3b63 process 537342 exited: signal: terminated; loop log: time=2026-12-16T13:58:54.838+01:00 level=WARN msg="shed: loop received a terminating signal and ends without an envelope" trace=96fb7bd8c20642ce loop_id=3d25d5288f2b3b63 signal=terminated; step stderr: time=2026-12-16T13:34:09.429+01:00 level=WARN msg="shuttle: session state disagrees" trace=5fa180f63c98e5fa strandGUID=0cf9d8a4bdbe1c395f5f755ff7b4aa6c loop=running state=idle-stalled cause=api-error stands=loop; stopped shuttle runs: ly:peer-ssh-entry-link:weaver
status error: shedverbs: step Weave interrupted (loop-exited); way forward: read loop.trace_copy and loop.stderr_path, apply the interrupted rule under loop.interrupt_policy, then re-run lym shed step peer-ssh-entry-link --until-stop
```

producer: Weave
state: failed
anomaly: interrupted-stop
history_entries: 18
trace_file: /home/knatte/Code/loomyard-LYMHUB/peer-ssh-entry-link/.lym/logs/trace-20261216T113234Z-5fa180f63c98e5fa-2362681.log

history:
- Preflight / done / 2026-12-16T09:47:59Z
- Record-Seed / done / 2026-12-16T09:48:02Z
- Ahead-Check / done / 2026-12-16T09:48:04Z
- Ahead-Await / done / 2026-12-16T09:48:07Z
- Drift-Baseline / skipped / 2026-12-16T09:48:11Z
- Parts-Write / skipped / 2026-12-16T09:48:14Z
- Parts-Plan-Write / skipped / 2026-12-16T09:48:16Z
- Plan-Write / done / 2026-12-16T10:26:59Z
- Plan-Bouncer / stuck / 2026-12-16T10:27:40Z / routed to Plan-Burler-Review
- Plan-Burler-Review / stuck / 2026-12-16T11:19:34Z / routed to Plan-Burler-Fix
- Plan-Burler-Fix / stuck / 2026-12-16T11:24:59Z / routed to Plan-Bouncer
- Plan-Bouncer / stuck / 2026-12-16T11:25:32Z / routed to Plan-Burler-Review
- Plan-Burler-Review / stuck / 2026-12-16T11:27:45Z / routed to Plan-Burler-Fix
- Plan-Burler-Fix / stuck / 2026-12-16T11:27:56Z / routed to Plan-Bouncer
- Plan-Bouncer / done / 2026-12-16T11:28:15Z
- Dependency-Await / done / 2026-12-16T11:32:33Z
- Drift-Await / skipped / 2026-12-16T11:32:34Z
- Drift-Expect / skipped / 2026-12-16T11:32:36Z
