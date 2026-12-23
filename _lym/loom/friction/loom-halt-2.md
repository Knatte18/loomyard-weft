loom halted blocked at Code-Burler-Fix

```
Code-Burler-Fix round 1's gate stopped on a failure that no fix or review round mends: The gate merged the parent branch's tip 9526eb8c88db4707aa04cd351016194814ed6757 and ran again on the merged tree; full log: /home/knatte/Code/loomyard-LYMHUB/dobby-pass-wave-followup-ac39a7/.lym/verify/verify-6.log; the accepted review is kept, so a resume with "lym loom resume" once that is settled runs the fixer again over the same review, and its gate runs again
```

producer: Code-Burler-Fix
state: blocked
anomaly: escalation-to-human
history_entries: 11
trace_file: /home/knatte/Code/loomyard-LYMHUB/dobby-pass-wave-followup-ac39a7/.lym/logs/trace-20261223T165250Z-38589ba32b6ad049-2552562.log

history:
- Preflight / done / 2026-12-23T16:20:14Z
- Record-Write / done / 2026-12-23T16:20:16Z
- Drift-Baseline / skipped / 2026-12-23T16:20:18Z
- Drift-Await / skipped / 2026-12-23T16:20:19Z
- Drift-Expect / skipped / 2026-12-23T16:20:20Z
- Darn-Write / stuck / 2026-12-23T16:39:37Z
- Darn-Write / done / 2026-12-23T16:43:50Z
- Drift-Verify / skipped / 2026-12-23T16:43:51Z
- Code-Bouncer / stuck / 2026-12-23T16:44:25Z / routed to Code-Burler-Review
- Code-Burler-Review / stuck / 2026-12-23T16:52:49Z / routed to Code-Burler-Fix
- Code-Burler-Fix / stuck / 2026-12-23T17:16:02Z
