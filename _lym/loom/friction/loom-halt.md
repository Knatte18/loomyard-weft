loom halted blocked at Code-Burler-Fix

```
Code-Burler-Fix round 1's gate stopped on a failure that no fix or review round mends: The verify command's run got no verdict from the farm, for the farm's own state, so no test judged the code: gate test got no verdict from the farm: tier1 (not run). No change to the code mends it, so the run stops here; resuming it runs the gate again, and the farm has to take runs before that run, which `lym gate status` shows; full log: /home/knatte/Code/loomyard-LYMHUB/farm-pair-watch-limit-decisions/.lym/verify/verify-3.log; the accepted review is kept, so a resume with "lym loom resume" once that is settled runs the fixer again over the same review, and its gate runs again
```

producer: Code-Burler-Fix
state: blocked
anomaly: escalation-to-human
history_entries: 10
trace_file: /home/knatte/Code/loomyard-LYMHUB/farm-pair-watch-limit-decisions/.lym/logs/trace-20261225T114456Z-1c7ca6164f702d5b-3400676.log

history:
- Preflight / done / 2026-12-25T11:32:02Z
- Record-Write / done / 2026-12-25T11:32:04Z
- Drift-Baseline / skipped / 2026-12-25T11:32:06Z
- Drift-Await / skipped / 2026-12-25T11:32:07Z
- Drift-Expect / skipped / 2026-12-25T11:32:08Z
- Darn-Write / done / 2026-12-25T11:41:17Z
- Drift-Verify / skipped / 2026-12-25T11:41:19Z
- Code-Bouncer / stuck / 2026-12-25T11:41:39Z / routed to Code-Burler-Review
- Code-Burler-Review / stuck / 2026-12-25T11:44:55Z / routed to Code-Burler-Fix
- Code-Burler-Fix / stuck / 2026-12-25T11:47:03Z
