loom halted blocked at Code-Burler-Fix

```
Code-Burler-Fix round 1's gate stopped on a failure that no fix or review round mends: The verify command's only failures are test packages over their time budget, their cost baseline or their merge base's test count: github.com/Knatte18/loomyard/internal/configcli; the change under test edits the test or fixture files of github.com/Knatte18/loomyard/internal/configcli; tier1 github.com/Knatte18/loomyard/internal/configcli rose past its cost baseline on septim in its run, and its re-run measured every rise past its allowance again: CPU seconds 8.8, 0.3 past the 8.5 a baseline of 5.0 allows, the CPU allowance holding 1s of slack for nois.... No rerun or fixer mends it, so the run stops here; way forward: send the run back to cut each named package's tests to a few broad ones under PATTERN-test-speed, to make a new test a row or an assertion of an existing table-driven test or flow, or, for a cost or a test count the change must raise, to state it with "lym gate baseline raise <package> --reason <why>", then resume it; each package's budget finding line in the output names what rose; full log: /home/knatte/Code/loomyard-LYMHUB/second-language-setup/.lym/verify/verify-5.log; the accepted review is kept, so a resume with "lym loom resume" once that is settled hands the finished fix to judgment
```

producer: Code-Burler-Fix
state: blocked
anomaly: escalation-to-human
history_entries: 10
trace_file: /home/knatte/Code/loomyard-LYMHUB/second-language-setup/.lym/logs/trace-20261226T181317Z-174bc0ab7cc1fad0-2412991.log

history:
- Preflight / done / 2026-12-26T17:50:03Z
- Record-Write / done / 2026-12-26T17:50:04Z
- Drift-Baseline / skipped / 2026-12-26T17:50:06Z
- Drift-Await / skipped / 2026-12-26T17:50:08Z
- Drift-Expect / skipped / 2026-12-26T17:50:09Z
- Darn-Write / done / 2026-12-26T18:07:32Z
- Drift-Verify / skipped / 2026-12-26T18:07:34Z
- Code-Bouncer / stuck / 2026-12-26T18:08:08Z / routed to Code-Burler-Review
- Code-Burler-Review / stuck / 2026-12-26T18:13:16Z / routed to Code-Burler-Fix
- Code-Burler-Fix / stuck / 2026-12-26T18:29:35Z
