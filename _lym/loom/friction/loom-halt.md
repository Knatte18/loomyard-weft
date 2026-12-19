loom halted blocked at Finalize

```
landing escalate: the fixer of Finalize found a fix that needs a decision the decision record does not make; report: /home/knatte/Code/loomyard-LYMHUB/test-fold-ideengine/.lym/loom/Finalize-fixer-report.md; conflict: No test failed and nothing compiled wrong, so there is nothing to fix on the task branch; I made no commit. The landing gate never ran: its log ends with the call's host as farm and no listed peer able to take tier2. The farm on septim runs lym build 640e73fa36fb, this hub runs build f0f8dc96c44b, and this machine holds no verified release. `lym gate status` still reports the same, with the farm `up: false`. The way forward is the operator's: install the hub's `lym` on septim through the peer setup script from a shell outside any lym session, or let the gate run on this machine. The decision record pins the farm host only for the tier2 after-figures run, not for the landing gate, so whether Finalize may run its gate on this machine instead is a decision the record does not make. Once the farm takes runs again, or the gate runs locally, Finalize can re-run its gate on head 1b4b2170a unchanged.; way forward: record the deciding decision with `lym loom decision add` in the task worktree, then `lym loom resume`; once the task's scope is closed, record the call as a ruling with `lym loom decision rule --by parent` and file only work the run does not do as a board note in the task's project, settle the conflict on the task branch so the record's decisions hold, then `lym loom resume`
```

producer: Finalize
state: blocked
anomaly: escalation-to-human
history_entries: 15
trace_file: /home/knatte/Code/loomyard-LYMHUB/test-fold-ideengine/.lym/logs/trace-20261219T205007Z-9832100081a681c4-2481557.log

history:
- Preflight / done / 2026-12-19T20:07:07Z
- Record-Write / done / 2026-12-19T20:07:09Z
- Drift-Baseline / skipped / 2026-12-19T20:07:11Z
- Drift-Await / skipped / 2026-12-19T20:07:13Z
- Drift-Expect / skipped / 2026-12-19T20:07:14Z
- Darn-Write / done / 2026-12-19T20:19:17Z
- Drift-Verify / skipped / 2026-12-19T20:19:21Z
- Code-Bouncer / stuck / 2026-12-19T20:20:02Z / routed to Code-Burler-Review
- Code-Burler-Review / stuck / 2026-12-19T20:26:25Z / routed to Code-Burler-Fix
- Code-Burler-Fix / stuck / 2026-12-19T20:46:57Z / routed to Code-Bouncer
- Code-Bouncer / done / 2026-12-19T20:47:17Z
- Drift-Recheck / skipped / 2026-12-19T20:47:19Z
- Describe / done / 2026-12-19T20:50:03Z
- PR-Review / done / 2026-12-19T20:50:05Z
- Finalize / stuck / 2026-12-19T20:52:23Z
