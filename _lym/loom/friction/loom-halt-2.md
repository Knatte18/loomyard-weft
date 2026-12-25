loom halted blocked at Code-Burler-Fix

```
Code-Burler-Fix round 1's gate stopped on a failure that no fix or review round mends: The verify command's only failures are test packages over their time budget, their cost baseline or their merge base's test count: github.com/Knatte18/loomyard/internal/fabricengine; the change under test edits no test or fixture file of them; tier1 github.com/Knatte18/loomyard/internal/fabricengine rose past its cost baseline on septim in its run, and its re-run measured every rise past its allowance again: CPU seconds 25.1, 1.3 past the 23.8 a baseline of 15.2 allows, the CPU allowance holding 1s of slack fo.... No rerun or fixer mends it, so the run stops here; way forward: send the run back to cut each named package's tests to a few broad ones under PATTERN-test-speed, to make a new test a row or an assertion of an existing table-driven test or flow, or, for a cost or a test count the change must raise, to state it with "lym gate baseline raise <package> --reason <why>", then resume it; each package's budget finding line in the output names what rose; full log: /home/knatte/Code/loomyard-LYMHUB/report-subdirectory-anchor/.lym/verify/verify-5.log; the accepted review is kept, so a resume with "lym loom resume" once that is settled hands the finished fix to judgment
```

producer: Code-Burler-Fix
state: blocked
anomaly: escalation-to-human
history_entries: 11
trace_file: /home/knatte/Code/loomyard-LYMHUB/report-subdirectory-anchor/.lym/logs/trace-20261225T194408Z-aa3e33db5681bc6d-637862.log

history:
- Preflight / done / 2026-12-25T19:29:13Z
- Record-Write / done / 2026-12-25T19:29:16Z
- Drift-Baseline / skipped / 2026-12-25T19:29:18Z
- Drift-Await / skipped / 2026-12-25T19:29:20Z
- Drift-Expect / skipped / 2026-12-25T19:29:22Z
- Darn-Write / stuck / 2026-12-25T19:34:57Z
- Darn-Write / done / 2026-12-25T19:39:40Z
- Drift-Verify / skipped / 2026-12-25T19:39:41Z
- Code-Bouncer / stuck / 2026-12-25T19:40:14Z / routed to Code-Burler-Review
- Code-Burler-Review / stuck / 2026-12-25T19:44:07Z / routed to Code-Burler-Fix
- Code-Burler-Fix / stuck / 2026-12-25T19:58:58Z
