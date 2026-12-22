loom halted failed at Darn-Write

```
loop-ended-by-lym: loop f88567c1bab5f195 ended without an envelope; its output is in /home/knatte/Code/loomyard-LYMHUB/lym-long-lived-heap-cut/.lym/shed/lym-long-lived-heap-cut/steps/loop.log; step Darn-Write was in flight under trace 6658930bbb88f5b7; loop exit: lym shed: loop f88567c1bab5f195 received signal terminated from lym's end of the run's processes by process 3180797 (/home/knatte/go/bin/lym beam stop --all --detached) at 2026-12-20T11:12:55Z and ends without an envelope; step stderr: time=2026-12-20T12:09:44.093+01:00 level=WARN msg="loomshed: verify gate failed" trace=6658930bbb88f5b7 gate="Darn-Write gate" attempt=1 exitCode=1 runnerCrash=false memoryPressure=false log=/home/knatte/Code/loomyard-LYMHUB/lym-long-lived-heap-cut/.lym/verify/verify-9.log; stopped shuttle runs: ly:lym-long-lived-heap-cut:gate-fixer; left runs whose output files all exist: ly:lym-long-lived-heap-cut:darn
status error: shedverbs: step Darn-Write interrupted (loop-ended-by-lym); way forward: lym ended the loop on purpose, so re-run lym shed step lym-long-lived-heap-cut --until-stop only when the run is meant to go on
```

producer: Darn-Write
state: failed
anomaly: deliberate-stop
history_entries: 6
trace_file: /home/knatte/Code/loomyard-LYMHUB/lym-long-lived-heap-cut/.lym/logs/trace-20261220T110829Z-6658930bbb88f5b7-3168756.log

history:
- Preflight / done / 2026-12-20T10:34:58Z
- Record-Write / done / 2026-12-20T10:35:00Z
- Drift-Baseline / skipped / 2026-12-20T10:35:02Z
- Drift-Await / skipped / 2026-12-20T10:35:03Z
- Drift-Expect / skipped / 2026-12-20T10:35:04Z
- Darn-Write / stuck / 2026-12-20T11:08:28Z
