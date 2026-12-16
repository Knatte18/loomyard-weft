loom halted failed at Finalize

```
loop-exited: loop 0ba795b12bcb2df2 ended without an envelope; its output is in /home/knatte/Code/loomyard-LYMHUB/tenter-check-timeout/.lym/shed/tenter-check-timeout/steps/loop.log; step Finalize was in flight under trace 318b538845479dfb; loop exit: lym shed: loop 0ba795b12bcb2df2 received signal terminated and ends without an envelope | lym shed: loop 0ba795b12bcb2df2 process 3030083 exited: signal: terminated; loop log: time=2026-12-16T13:58:54.841+01:00 level=WARN msg="shed: loop received a terminating signal and ends without an envelope" trace=e52db4fecff4dd28 loop_id=0ba795b12bcb2df2 signal=terminated
status error: shedverbs: step Finalize interrupted (loop-exited); way forward: read loop.trace_copy and loop.stderr_path, apply the interrupted rule under loop.interrupt_policy, then re-run lym shed step tenter-check-timeout --until-stop
```

producer: Finalize
state: failed
anomaly: interrupted-stop
history_entries: 14
trace_file: /home/knatte/Code/loomyard-LYMHUB/tenter-check-timeout/.lym/logs/trace-20261216T124513Z-318b538845479dfb-3338158.log

history:
- Preflight / done / 2026-12-16T11:56:17Z
- Record-Write / done / 2026-12-16T11:56:20Z
- Drift-Baseline / skipped / 2026-12-16T11:56:28Z
- Drift-Await / skipped / 2026-12-16T11:56:32Z
- Drift-Expect / skipped / 2026-12-16T11:56:36Z
- Darn-Write / done / 2026-12-16T12:01:33Z
- Drift-Verify / skipped / 2026-12-16T12:01:34Z
- Code-Bouncer / stuck / 2026-12-16T12:31:37Z / routed to Code-Burler-Review
- Code-Burler-Review / stuck / 2026-12-16T12:38:51Z / routed to Code-Burler-Fix
- Code-Burler-Fix / stuck / 2026-12-16T12:43:22Z / routed to Code-Bouncer
- Code-Bouncer / done / 2026-12-16T12:43:57Z
- Drift-Recheck / skipped / 2026-12-16T12:43:59Z
- Describe / done / 2026-12-16T12:45:10Z
- PR-Review / done / 2026-12-16T12:45:12Z
