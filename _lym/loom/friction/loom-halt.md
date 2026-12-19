loom halted failed at Code-Burler-Fix

```
loop-exited: loop 9b578df3bb96b96a ended without an envelope; its output is in /home/knatte/Code/loomyard-LYMHUB/fixture-pair-add-followup-603b7a/.lym/shed/fixture-pair-add-followup-603b7a/steps/loop.log; step Code-Burler-Fix was in flight under trace 2b2baab99a7036be; loop exit: not recorded, since no process marked the loop's exit, and the machine has booted since the loop started, so a stop of the machine likely ended it; stopped shuttle runs: ly:fixture-pair-add-followup-603b7a:code-burler-fix
status error: shedverbs: step Code-Burler-Fix interrupted (loop-exited); way forward: read loop.trace_copy and loop.stderr_path, apply the interrupted rule under loop.interrupt_policy, then re-run lym shed step fixture-pair-add-followup-603b7a --until-stop
```

producer: Code-Burler-Fix
state: failed
anomaly: interrupted-stop
history_entries: 9
trace_file: /home/knatte/Code/loomyard-LYMHUB/fixture-pair-add-followup-603b7a/.lym/logs/trace-20261219T172647Z-2b2baab99a7036be-3473166.log

history:
- Preflight / done / 2026-12-19T17:02:28Z
- Record-Write / done / 2026-12-19T17:02:33Z
- Drift-Baseline / skipped / 2026-12-19T17:02:39Z
- Drift-Await / skipped / 2026-12-19T17:02:44Z
- Drift-Expect / skipped / 2026-12-19T17:02:50Z
- Darn-Write / done / 2026-12-19T17:21:13Z
- Drift-Verify / skipped / 2026-12-19T17:21:15Z
- Code-Bouncer / stuck / 2026-12-19T17:21:39Z / routed to Code-Burler-Review
- Code-Burler-Review / stuck / 2026-12-19T17:26:45Z / routed to Code-Burler-Fix
