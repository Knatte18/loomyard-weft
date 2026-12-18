loom halted blocked at Finalize

```
landing stop: landing gate's only failures are test packages over their time budget or their cost baseline: github.com/Knatte18/loomyard/internal/loomcli, github.com/Knatte18/loomyard/internal/shedarbiter, after merging parent branch "main", so no rerun or fixer runs; output: /home/knatte/Code/loomyard-LYMHUB/stencil-shared-run-calls/.lym/verify/verify-15.log; way forward: send the run back to cut each named package's tests to a few broad ones under PATTERN-test-speed, or, for a cost the change must raise, to state it with "lym gate baseline raise <package> --reason <why>", then resume it; each package's budget finding line in the output names what rose
```

producer: Finalize
state: blocked
anomaly: escalation-to-human
history_entries: 17
trace_file: /home/knatte/Code/loomyard-LYMHUB/stencil-shared-run-calls/.lym/logs/trace-20261218T155031Z-3b52d1a4446b931c-643960.log

history:
- Preflight / done / 2026-12-18T14:43:15Z
- Record-Write / done / 2026-12-18T14:43:18Z
- Drift-Baseline / skipped / 2026-12-18T14:43:21Z
- Drift-Await / skipped / 2026-12-18T14:43:25Z
- Drift-Expect / skipped / 2026-12-18T14:43:27Z
- Darn-Write / done / 2026-12-18T14:54:27Z
- Drift-Verify / skipped / 2026-12-18T14:54:29Z
- Code-Bouncer / stuck / 2026-12-18T14:55:11Z / routed to Code-Burler-Review
- Code-Burler-Review / stuck / 2026-12-18T15:00:39Z / routed to Code-Burler-Fix
- Code-Burler-Fix / stuck / 2026-12-18T15:05:16Z / routed to Code-Bouncer
- Code-Bouncer / done / 2026-12-18T15:06:26Z
- Drift-Recheck / skipped / 2026-12-18T15:06:28Z
- Describe / done / 2026-12-18T15:08:14Z
- PR-Review / done / 2026-12-18T15:08:16Z
- Finalize / stuck / 2026-12-18T15:21:29Z / repeats 1, last at 2026-12-18T15:49:51Z
- Finalize / goto / 2026-12-18T15:50:20Z
- Finalize / stuck / 2026-12-18T16:12:00Z
