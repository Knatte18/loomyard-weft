loom halted blocked at Code-Burler-Fix

```
Code-Burler-Fix round 1's gate stopped on a failure that no fix or review round mends: The verify command's only failures are test packages over their time budget or their cost baseline: github.com/Knatte18/loomyard/internal/landingshed; the change under test edits the test or fixture files of github.com/Knatte18/loomyard/internal/landingshed; the branch lacks the landings that set the cost baselines of github.com/Knatte18/loomyard/internal/landingshed; tier1 github.com/Knatte18/loomyard/internal/landingshed rose past its cost baseline on septim in its run, and its re-run measured every rise past its allowance again: processes 1535, 35 past the 1500 a baseline of 1250 allows, git calls 1535, 35 past the 1500 a baseline .... No rerun or fixer mends it, so the run stops here; way forward: send the run back to merge its parent branch, which holds the landings that set the cost baselines of github.com/Knatte18/loomyard/internal/landingshed, then resume it; cut a package's tests or state its rise only for a finding that still stands after the merge; each package's budget finding line in the output names what rose; full log: /home/knatte/Code/loomyard-LYMHUB/test-growth-guard/.lym/verify/verify-5.log; the accepted review is kept, so a resume with "lym loom resume" once that is settled hands the finished fix to judgment
```

producer: Code-Burler-Fix
state: blocked
anomaly: escalation-to-human
history_entries: 10
trace_file: /home/knatte/Code/loomyard-LYMHUB/test-growth-guard/.lym/logs/trace-20261219T145927Z-ba2be69894a7f1d2-697695.log

history:
- Preflight / done / 2026-12-19T14:41:12Z
- Record-Write / done / 2026-12-19T14:41:14Z
- Drift-Baseline / skipped / 2026-12-19T14:41:16Z
- Drift-Await / skipped / 2026-12-19T14:41:18Z
- Drift-Expect / skipped / 2026-12-19T14:41:19Z
- Darn-Write / done / 2026-12-19T14:54:05Z
- Drift-Verify / skipped / 2026-12-19T14:54:07Z
- Code-Bouncer / stuck / 2026-12-19T14:54:35Z / routed to Code-Burler-Review
- Code-Burler-Review / stuck / 2026-12-19T14:59:24Z / routed to Code-Burler-Fix
- Code-Burler-Fix / stuck / 2026-12-19T15:19:51Z
