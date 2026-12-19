loom halted failed at Finalize

```
loop-exited: loop 6a4a6b21719ba856 ended without an envelope; its output is in /home/knatte/Code/loomyard-LYMHUB/dobby-pass-pause-followup-ed4690/.lym/shed/dobby-pass-pause-followup-ed4690/steps/loop.log; step Finalize was in flight under trace 253b423d56c78e25; loop exit: not recorded, since no process marked the loop's exit, and the machine has booted since the loop started, so a stop of the machine likely ended it; stopped shuttle runs: ly:dobby-pass-pause-followup-ed4690:fixer
status error: shedverbs: step Finalize interrupted (loop-exited); way forward: read loop.trace_copy and loop.stderr_path, apply the interrupted rule under loop.interrupt_policy, then re-run lym shed step dobby-pass-pause-followup-ed4690 --until-stop
```

producer: Finalize
state: failed
anomaly: interrupted-stop
history_entries: 14
trace_file: /home/knatte/Code/loomyard-LYMHUB/dobby-pass-pause-followup-ed4690/.lym/logs/trace-20261219T173101Z-253b423d56c78e25-3558177.log

history:
- Preflight / done / 2026-12-19T17:02:30Z
- Record-Write / done / 2026-12-19T17:02:35Z
- Drift-Baseline / skipped / 2026-12-19T17:02:42Z
- Drift-Await / skipped / 2026-12-19T17:02:47Z
- Drift-Expect / skipped / 2026-12-19T17:02:53Z
- Darn-Write / done / 2026-12-19T17:16:25Z
- Drift-Verify / skipped / 2026-12-19T17:16:27Z
- Code-Bouncer / stuck / 2026-12-19T17:16:50Z / routed to Code-Burler-Review
- Code-Burler-Review / stuck / 2026-12-19T17:21:35Z / routed to Code-Burler-Fix
- Code-Burler-Fix / stuck / 2026-12-19T17:28:58Z / routed to Code-Bouncer
- Code-Bouncer / done / 2026-12-19T17:29:16Z
- Drift-Recheck / skipped / 2026-12-19T17:29:19Z
- Describe / done / 2026-12-19T17:30:44Z
- PR-Review / done / 2026-12-19T17:30:49Z
