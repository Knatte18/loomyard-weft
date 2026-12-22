loom halted blocked at Finalize

```
landing stop: landing gate's only failures are test packages over their time budget, their cost baseline or their merge base's test count: github.com/Knatte18/loomyard/internal/creelcli; the change under test edits the test or fixture files of github.com/Knatte18/loomyard/internal/creelcli, after merging parent branch "main", so no rerun or fixer runs; output: /home/knatte/Code/loomyard-LYMHUB/tent-out-3-code-runs/.lym/verify/verify-5.log; way forward: send the run back to cut each named package's tests to a few broad ones under PATTERN-test-speed, to make a new test a row or an assertion of an existing table-driven test or flow, or, for a cost or a test count the change must raise, to state it with "lym gate baseline raise <package> --reason <why>", then run "lym loom goto --to Finalize" and "lym loom resume" in the task worktree; each package's budget finding line in the output names what rose
```

producer: Finalize
state: blocked
anomaly: escalation-to-human
history_entries: 15
trace_file: /home/knatte/Code/loomyard-LYMHUB/tent-out-3-code-runs/.lym/logs/trace-20261222T163103Z-942d04cde4caf4fb-2909255.log

history:
- Preflight / done / 2026-12-22T15:40:12Z
- Record-Write / done / 2026-12-22T15:40:16Z
- Drift-Baseline / skipped / 2026-12-22T15:40:19Z
- Drift-Await / skipped / 2026-12-22T15:40:21Z
- Drift-Expect / skipped / 2026-12-22T15:40:22Z
- Darn-Write / done / 2026-12-22T16:01:22Z
- Drift-Verify / skipped / 2026-12-22T16:01:25Z
- Code-Bouncer / stuck / 2026-12-22T16:02:02Z / routed to Code-Burler-Review
- Code-Burler-Review / stuck / 2026-12-22T16:08:18Z / routed to Code-Burler-Fix
- Code-Burler-Fix / stuck / 2026-12-22T16:22:53Z / routed to Code-Bouncer
- Code-Bouncer / done / 2026-12-22T16:23:19Z
- Drift-Recheck / skipped / 2026-12-22T16:23:23Z
- Describe / done / 2026-12-22T16:25:13Z
- PR-Review / done / 2026-12-22T16:25:16Z
- Finalize / stuck / 2026-12-22T16:31:00Z / repeats 1, last at 2026-12-22T16:36:08Z
