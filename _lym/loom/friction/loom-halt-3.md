loom halted blocked at Finalize

```
landing stop: landing gate's only failures are test packages over their time budget or their cost baseline: github.com/Knatte18/loomyard/internal/tendercli, after merging parent branch "main", so no rerun or fixer runs; output: /home/knatte/Code/loomyard-LYMHUB/tented-stuck-writer-no-revive/.lym/verify/verify-15.log; way forward: send the run back to cut each named package's tests to a few broad ones under PATTERN-test-speed, or, for a cost the change must raise, to state it with "lym gate baseline raise <package> --reason <why>", then resume it; each package's budget finding line in the output names what rose
```

producer: Finalize
state: blocked
anomaly: escalation-to-human
history_entries: 26
trace_file: /home/knatte/Code/loomyard-LYMHUB/tented-stuck-writer-no-revive/.lym/logs/trace-20261217T151506Z-5e6f6b221e6a45c7-4084584.log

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
- Darn-Write / goto / 2026-12-17T14:59:26Z
- Darn-Write / done / 2026-12-17T15:03:13Z
- Drift-Verify / skipped / 2026-12-17T15:03:14Z
- Code-Bouncer / stuck / 2026-12-17T15:03:50Z / routed to Code-Burler-Review
- Code-Burler-Review / stuck / 2026-12-17T15:07:25Z / routed to Code-Burler-Fix
- Code-Burler-Fix / stuck / 2026-12-17T15:13:10Z / routed to Code-Bouncer
- Code-Bouncer / done / 2026-12-17T15:13:30Z
- Drift-Recheck / skipped / 2026-12-17T15:13:45Z
- Describe / done / 2026-12-17T15:15:01Z
- PR-Review / done / 2026-12-17T15:15:03Z
- Finalize / stuck / 2026-12-17T15:24:12Z
