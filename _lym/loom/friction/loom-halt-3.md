loom halted blocked at Finalize

```
landing stop: landing gate's only failures are test packages over their time budget, their cost baseline or their merge base's test count: github.com/Knatte18/loomyard/internal/fabricengine; the change under test edits the test or fixture files of github.com/Knatte18/loomyard/internal/fabricengine, after merging parent branch "main", so no rerun or fixer runs; output: /home/knatte/Code/loomyard-LYMHUB/dobby-pass-wave-c21aa2-decisions/.lym/verify/verify-14.log; way forward: send the run back to cut each named package's tests to a few broad ones under PATTERN-test-speed, to make a new test a row or an assertion of an existing table-driven test or flow, or, for a cost or a test count the change must raise, to state it with "lym gate baseline raise <package> --reason <why>", then run "lym loom goto --to Finalize" and "lym loom resume" in the task worktree; each package's budget finding line in the output names what rose
```

producer: Finalize
state: blocked
anomaly: escalation-to-human
history_entries: 19
trace_file: /home/knatte/Code/loomyard-LYMHUB/dobby-pass-wave-c21aa2-decisions/.lym/logs/trace-20261223T141233Z-357531bcb8dc7ba7-382900.log

history:
- Preflight / done / 2026-12-20T09:09:09Z
- Record-Write / done / 2026-12-20T09:09:12Z
- Drift-Baseline / skipped / 2026-12-20T09:09:14Z
- Drift-Await / skipped / 2026-12-20T09:09:15Z
- Drift-Expect / skipped / 2026-12-20T09:09:17Z
- Darn-Write / done / 2026-12-20T09:40:49Z
- Drift-Verify / skipped / 2026-12-20T09:40:51Z
- Code-Bouncer / stuck / 2026-12-20T09:41:20Z / routed to Code-Burler-Review
- Code-Burler-Review / stuck / 2026-12-20T09:48:51Z / routed to Code-Burler-Fix
- Code-Burler-Fix / stuck / 2026-12-20T10:28:31Z / routed to Code-Bouncer
- Code-Bouncer / awaiting / 2026-12-20T10:28:55Z
- Code-Bouncer / stuck / 2026-12-20T10:30:00Z / routed to Code-Burler-Review
- Code-Burler-Review / stuck / 2026-12-20T10:33:21Z / routed to Code-Burler-Fix
- Code-Burler-Fix / stuck / 2026-12-23T13:58:40Z / routed to Code-Bouncer
- Code-Bouncer / done / 2026-12-23T14:00:14Z
- Drift-Recheck / skipped / 2026-12-23T14:00:17Z
- Describe / done / 2026-12-23T14:01:46Z
- PR-Review / done / 2026-12-23T14:01:48Z
- Finalize / stuck / 2026-12-23T14:12:31Z / repeats 1, last at 2026-12-23T14:15:51Z
