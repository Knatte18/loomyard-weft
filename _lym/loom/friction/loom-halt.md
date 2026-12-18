loom halted blocked at Finalize

```
landing stop: landing gate's only failures are test packages over their time budget or their cost baseline: github.com/Knatte18/loomyard/internal/boardcli, after merging parent branch "main", so no rerun or fixer runs; output: /home/knatte/Code/loomyard-LYMHUB/run-relay-split/.lym/verify/verify-8.log; way forward: send the run back to cut each named package's tests to a few broad ones under PATTERN-test-speed, or, for a cost the change must raise, to state it with "lym gate baseline raise <package> --reason <why>", then resume it; each package's budget finding line in the output names what rose
```

producer: Finalize
state: blocked
anomaly: escalation-to-human
history_entries: 17
trace_file: /home/knatte/Code/loomyard-LYMHUB/run-relay-split/.lym/logs/trace-20261218T131544Z-e0f21205a5bdea1a-1957083.log

history:
- Preflight / done / 2026-12-18T12:04:33Z
- Record-Write / done / 2026-12-18T12:04:37Z
- Drift-Baseline / skipped / 2026-12-18T12:04:44Z
- Drift-Await / skipped / 2026-12-18T12:04:48Z
- Drift-Expect / skipped / 2026-12-18T12:04:53Z
- Darn-Write / done / 2026-12-18T12:42:23Z
- Drift-Verify / skipped / 2026-12-18T12:42:25Z
- Code-Bouncer / stuck / 2026-12-18T12:42:45Z / routed to Code-Burler-Review
- Code-Burler-Review / stuck / 2026-12-18T12:49:52Z / routed to Code-Burler-Fix
- Code-Burler-Fix / stuck / 2026-12-18T13:10:30Z / routed to Code-Bouncer
- Code-Bouncer / awaiting / 2026-12-18T13:11:03Z
- Code-Bouncer / awaiting / 2026-12-18T13:11:08Z
- Code-Bouncer / done / 2026-12-18T13:13:15Z
- Drift-Recheck / skipped / 2026-12-18T13:13:17Z
- Describe / done / 2026-12-18T13:15:41Z
- PR-Review / done / 2026-12-18T13:15:43Z
- Finalize / stuck / 2026-12-18T13:24:19Z
