loom halted blocked at Finalize

```
landing stop: landing gate's only failures are test packages over their time budget or their cost baseline: github.com/Knatte18/loomyard/internal/shedadapters; the change under test edits the test or fixture files of github.com/Knatte18/loomyard/internal/shedadapters, after merging parent branch "main", so no rerun or fixer runs; output: /home/knatte/Code/loomyard-LYMHUB/burler-fix-rerun-no-review/.lym/verify/verify-5.log; way forward: send the run back to cut each named package's tests to a few broad ones under PATTERN-test-speed, or, for a cost the change must raise, to state it with "lym gate baseline raise <package> --reason <why>", then resume it; each package's budget finding line in the output names what rose
```

producer: Finalize
state: blocked
anomaly: escalation-to-human
history_entries: 15
trace_file: /home/knatte/Code/loomyard-LYMHUB/burler-fix-rerun-no-review/.lym/logs/trace-20261218T172000Z-eb88405159119c99-2729264.log

history:
- Preflight / done / 2026-12-18T16:27:50Z
- Record-Write / done / 2026-12-18T16:27:54Z
- Drift-Baseline / skipped / 2026-12-18T16:27:56Z
- Drift-Await / skipped / 2026-12-18T16:27:59Z
- Drift-Expect / skipped / 2026-12-18T16:28:02Z
- Darn-Write / done / 2026-12-18T16:33:59Z
- Drift-Verify / skipped / 2026-12-18T16:34:01Z
- Code-Bouncer / stuck / 2026-12-18T16:34:35Z / routed to Code-Burler-Review
- Code-Burler-Review / stuck / 2026-12-18T16:40:32Z / routed to Code-Burler-Fix
- Code-Burler-Fix / stuck / 2026-12-18T17:16:55Z / routed to Code-Bouncer
- Code-Bouncer / done / 2026-12-18T17:18:18Z
- Drift-Recheck / skipped / 2026-12-18T17:18:22Z
- Describe / done / 2026-12-18T17:19:53Z
- PR-Review / done / 2026-12-18T17:19:57Z
- Finalize / stuck / 2026-12-18T17:30:24Z
