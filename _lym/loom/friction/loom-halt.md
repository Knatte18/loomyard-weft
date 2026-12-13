loom halted blocked at Finalize

```
landing stop: landing gate's only failures are test packages over their time budget: github.com/Knatte18/loomyard/internal/creelcli, after merging parent branch "main", so no rerun or fixer runs; output: /home/knatte/Code/loomyard-LYMHUB/remove-closed-area/.lym/verify/verify-6.log; way forward: send the run back to cut each named package's tests to a few broad ones under PATTERN-test-speed, then resume it; the budget finding in the output names each package's measured times, budget and slowest tests
```

producer: Finalize
state: blocked
anomaly: escalation-to-human
history_entries: 15
trace_file: /home/knatte/Code/loomyard-LYMHUB/remove-closed-area/.lym/logs/trace-20261213T140822Z-036e6553389e7fa0-2796661.log

history:
- Preflight / done / 2026-12-13T13:24:28Z
- Record-Write / done / 2026-12-13T13:24:29Z
- Drift-Baseline / skipped / 2026-12-13T13:24:30Z
- Drift-Await / skipped / 2026-12-13T13:24:30Z
- Drift-Expect / skipped / 2026-12-13T13:24:30Z
- Darn-Write / done / 2026-12-13T13:50:14Z
- Drift-Verify / skipped / 2026-12-13T13:50:15Z
- Code-Bouncer / stuck / 2026-12-13T13:50:39Z / routed to Code-Burler-Review
- Code-Burler-Review / stuck / 2026-12-13T13:57:31Z / routed to Code-Burler-Fix
- Code-Burler-Fix / stuck / 2026-12-13T14:05:43Z / routed to Code-Bouncer
- Code-Bouncer / done / 2026-12-13T14:06:10Z
- Drift-Recheck / skipped / 2026-12-13T14:06:10Z
- Describe / done / 2026-12-13T14:08:21Z
- PR-Review / done / 2026-12-13T14:08:22Z
- Finalize / stuck / 2026-12-13T14:21:14Z
