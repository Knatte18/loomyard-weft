loom halted blocked at Finalize

```
landing stop: landing gate's only failures are test packages over their time budget, their cost baseline or their merge base's test count: github.com/Knatte18/loomyard/internal/reedengine; the change under test edits no test or fixture file of them, after merging parent branch "main", so no rerun or fixer runs; output: /home/knatte/Code/loomyard-LYMHUB/rewrite-trial-rest/.lym/verify/verify-1.log; way forward: send the run back to cut each named package's tests to a few broad ones under PATTERN-test-speed, to make a new test a row or an assertion of an existing table-driven test or flow, or, for a cost or a test count the change must raise, to state it with "lym gate baseline raise <package> --reason <why>", then run "lym loom goto --to Finalize" and "lym loom resume" in the task worktree; each package's budget finding line in the output names what rose
```

producer: Finalize
state: blocked
anomaly: escalation-to-human
history_entries: 12
trace_file: /home/knatte/Code/loomyard-LYMHUB/rewrite-trial-rest/.lym/logs/trace-20261224T120236Z-17e3b07a6e553470-2121552.log

history:
- Preflight / done / 2026-12-23T20:14:32Z
- Record-Write / done / 2026-12-23T20:14:35Z
- Drift-Baseline / skipped / 2026-12-23T20:14:39Z
- Drift-Await / skipped / 2026-12-23T20:14:42Z
- Drift-Expect / skipped / 2026-12-23T20:14:43Z
- Sampler-Session / done / 2026-12-24T12:01:16Z
- Drift-Verify / skipped / 2026-12-24T12:01:18Z
- Code-Bouncer / skipped / 2026-12-24T12:01:20Z
- Drift-Recheck / skipped / 2026-12-24T12:01:20Z
- Describe / done / 2026-12-24T12:02:32Z
- PR-Review / done / 2026-12-24T12:02:34Z
- Finalize / stuck / 2026-12-24T12:05:07Z
