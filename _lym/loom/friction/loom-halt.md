loom halted blocked at Code-Burler-Fix

```
Code-Burler-Fix round 1's gate stopped on a failure that no fix or review round mends: The verify command's only failures are test packages over their time budget or their cost baseline: github.com/Knatte18/loomyard/internal/battencli; the change under test edits no test or fixture file of them; tier1 github.com/Knatte18/loomyard/internal/battencli rose past its cost baseline on septim in its run, and its re-run measured every rise past its allowance again: processes 8583, 2026.2 past the 6556.8 a baseline of 5464 allows, git calls 8583, 2026.2 past the 6556.8 a.... No rerun or fixer mends it, so the run stops here; way forward: send the run back to cut each named package's tests to a few broad ones under PATTERN-test-speed, or, for a cost the change must raise, to state it with "lym gate baseline raise <package> --reason <why>", then resume it; each package's budget finding line in the output names what rose; full log: /home/knatte/Code/loomyard-LYMHUB/dobby-pass-wave-followup-0ae4d0/.lym/verify/verify-5.log; the accepted review is kept, so a resume with "lym loom resume" once that is settled hands the finished fix to judgment
```

producer: Code-Burler-Fix
state: blocked
anomaly: escalation-to-human
history_entries: 10
trace_file: /home/knatte/Code/loomyard-LYMHUB/dobby-pass-wave-followup-0ae4d0/.lym/logs/trace-20261219T124838Z-6671b6cdff98d5be-2737402.log

history:
- Preflight / done / 2026-12-19T12:30:51Z
- Record-Write / done / 2026-12-19T12:30:53Z
- Drift-Baseline / skipped / 2026-12-19T12:30:57Z
- Drift-Await / skipped / 2026-12-19T12:30:58Z
- Drift-Expect / skipped / 2026-12-19T12:31:03Z
- Darn-Write / done / 2026-12-19T12:41:37Z
- Drift-Verify / skipped / 2026-12-19T12:42:13Z
- Code-Bouncer / stuck / 2026-12-19T12:43:00Z / routed to Code-Burler-Review
- Code-Burler-Review / stuck / 2026-12-19T12:48:36Z / routed to Code-Burler-Fix
- Code-Burler-Fix / stuck / 2026-12-19T12:55:47Z
