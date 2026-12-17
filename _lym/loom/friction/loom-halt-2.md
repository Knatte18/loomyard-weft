loom halted blocked at Finalize

```
landing stop: landing gate's only failures are test packages over their time budget or their cost baseline: github.com/Knatte18/loomyard/internal/tendercli, after merging parent branch "main", so no rerun or fixer runs; output: /home/knatte/Code/loomyard-LYMHUB/tented-stuck-writer-no-revive/.lym/verify/verify-10.log; way forward: send the run back to cut each named package's tests to a few broad ones under PATTERN-test-speed, or, for a cost the change must raise, to state it with "lym gate baseline raise <package> --reason <why>", then resume it; each package's budget finding line in the output names what rose
```

producer: Finalize
state: blocked
anomaly: escalation-to-human
history_entries: 15
trace_file: /home/knatte/Code/loomyard-LYMHUB/tented-stuck-writer-no-revive/.lym/logs/trace-20261217T143023Z-4652c9d01dc33388-1748805.log

history:
- Preflight / done / 2026-12-17T13:53:03Z
- Record-Write / done / 2026-12-17T13:53:05Z
- Drift-Baseline / skipped / 2026-12-17T13:53:07Z
- Drift-Await / skipped / 2026-12-17T13:53:10Z
- Drift-Expect / skipped / 2026-12-17T13:53:11Z
- Darn-Write / done / 2026-12-17T13:58:37Z
- Drift-Verify / skipped / 2026-12-17T13:58:38Z
- Code-Bouncer / stuck / 2026-12-17T13:59:00Z / routed to Code-Burler-Review
- Code-Burler-Review / stuck / 2026-12-17T14:03:53Z / routed to Code-Burler-Fix
- Code-Burler-Fix / stuck / 2026-12-17T14:20:05Z / routed to Code-Bouncer
- Code-Bouncer / done / 2026-12-17T14:20:46Z
- Drift-Recheck / skipped / 2026-12-17T14:20:48Z
- Describe / done / 2026-12-17T14:22:13Z
- PR-Review / done / 2026-12-17T14:22:15Z
- Finalize / stuck / 2026-12-17T14:30:19Z / repeats 1, last at 2026-12-17T14:59:13Z
