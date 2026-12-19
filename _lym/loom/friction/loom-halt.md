loom halted blocked at Code-Burler-Fix

```
Code-Burler-Fix round 1's gate stopped on a failure that no fix or review round mends: The verify command's only failures are test packages over their time budget or their cost baseline: github.com/Knatte18/loomyard/internal/relayengine; the change under test edits the test or fixture files of github.com/Knatte18/loomyard/internal/relayengine; tier1 github.com/Knatte18/loomyard/internal/relayengine rose past its cost baseline on septim: processes 217, 215 past the 2 a baseline of 0 allows, git calls 214, 212 past the 2 a baseline of 0 allows. No rerun or fixer mends it, so the run stops here; way forward: send the run back to cut each named package's tests to a few broad ones under PATTERN-test-speed, or, for a cost the change must raise, to state it with "lym gate baseline raise <package> --reason <why>", then resume it; each package's budget finding line in the output names what rose; full log: /home/knatte/Code/loomyard-LYMHUB/answerer-records-decision/.lym/verify/verify-3.log; the accepted review is kept, so a resume with "lym loom resume" once that is settled hands the finished fix to judgment
```

producer: Code-Burler-Fix
state: blocked
anomaly: escalation-to-human
history_entries: 10
trace_file: /home/knatte/Code/loomyard-LYMHUB/answerer-records-decision/.lym/logs/trace-20261219T092252Z-0d5755d2b18e45b1-1831922.log

history:
- Preflight / done / 2026-12-19T09:06:03Z
- Record-Write / done / 2026-12-19T09:06:06Z
- Drift-Baseline / skipped / 2026-12-19T09:06:12Z
- Drift-Await / skipped / 2026-12-19T09:06:16Z
- Drift-Expect / skipped / 2026-12-19T09:06:18Z
- Darn-Write / done / 2026-12-19T09:16:31Z
- Drift-Verify / skipped / 2026-12-19T09:16:34Z
- Code-Bouncer / stuck / 2026-12-19T09:17:02Z / routed to Code-Burler-Review
- Code-Burler-Review / stuck / 2026-12-19T09:22:51Z / routed to Code-Burler-Fix
- Code-Burler-Fix / stuck / 2026-12-19T09:36:21Z
