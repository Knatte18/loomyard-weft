loom halted blocked at Code-Burler-Fix

```
Code-Burler-Fix round 1's gate stopped on a failure that no fix or review round mends: The verify command's only failures are test packages over their time budget, their cost baseline or their merge base's test count: github.com/Knatte18/loomyard/internal/preflightshed; the change under test edits the test or fixture files of github.com/Knatte18/loomyard/internal/preflightshed; the branch lacks the landings that set the cost baselines of github.com/Knatte18/loomyard/internal/preflightshed; tier1 github.com/Knatte18/loomyard/internal/preflightshed rose past its cost baseline on septim in its run, and its re-run measured every rise past its allowance again: processes 225, 23.4 past the 201.6 a baseline of 168 allows, git calls 225, 23.4 past the 201.6 a base.... No rerun or fixer mends it, so the run stops here; way forward: send the run back to merge its parent branch, which holds the landings that set the cost baselines of github.com/Knatte18/loomyard/internal/preflightshed, then resume it; cut a package's tests or state its rise only for a finding that still stands after the merge; each package's budget finding line in the output names what rose; full log: /home/knatte/Code/loomyard-LYMHUB/preflight-untracked-dot-lym/.lym/verify/verify-7.log; the accepted review is kept, so a resume with "lym loom resume" once that is settled hands the finished fix to judgment
```

producer: Code-Burler-Fix
state: blocked
anomaly: escalation-to-human
history_entries: 10
trace_file: /home/knatte/Code/loomyard-LYMHUB/preflight-untracked-dot-lym/.lym/logs/trace-20261220T085818Z-65c5c9efb2f216d4-1435625.log

history:
- Preflight / done / 2026-12-20T08:37:41Z
- Record-Write / done / 2026-12-20T08:37:44Z
- Drift-Baseline / skipped / 2026-12-20T08:37:47Z
- Drift-Await / skipped / 2026-12-20T08:37:52Z
- Drift-Expect / skipped / 2026-12-20T08:37:53Z
- Darn-Write / done / 2026-12-20T08:53:44Z
- Drift-Verify / skipped / 2026-12-20T08:53:47Z
- Code-Bouncer / stuck / 2026-12-20T08:54:21Z / routed to Code-Burler-Review
- Code-Burler-Review / stuck / 2026-12-20T08:58:16Z / routed to Code-Burler-Fix
- Code-Burler-Fix / stuck / 2026-12-20T09:33:28Z
