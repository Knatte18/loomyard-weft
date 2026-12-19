loom halted blocked at Weave

```
the plan-level verify stopped: every verify fixer is spent (2 ran) and the verify still does not pass. The verify command exited with code 1 and named no failing test. Full log: /home/knatte/Code/loomyard-LYMHUB/test-cut-webster/.lym/verify/verify-18.log; plan directory /home/knatte/Code/loomyard-LYMHUB/test-cut-webster/_lym/plan; state file /home/knatte/Code/loomyard-LYMHUB/test-cut-webster/_lym/weaver/state.json; last report /home/knatte/Code/loomyard-LYMHUB/test-cut-webster/_lym/weaver/reports/21-cli-cut-a1.yaml; journal /home/knatte/Code/loomyard-LYMHUB/test-cut-webster/_lym/weaver/journal.md; decision record /home/knatte/Code/loomyard-LYMHUB/test-cut-webster/_lym/discussion/decision-record.md; way forward: fix what the stop names, then re-step the Weave row
```

producer: Weave
state: blocked
anomaly: escalation-to-human
history_entries: 35
trace_file: /home/knatte/Code/loomyard-LYMHUB/test-cut-webster/.lym/logs/trace-20261219T174032Z-91d7b687e580027a-37500.log

history:
- Motif / done / 2026-12-19T14:22:23Z
- Discussion-Write / done / 2026-12-19T14:30:18Z
- Discussion-Bouncer / stuck / 2026-12-19T14:30:47Z / routed to Discussion-Burler-Review
- Discussion-Burler-Review / stuck / 2026-12-19T14:38:58Z / routed to Discussion-Burler-Fix
- Discussion-Burler-Fix / stuck / 2026-12-19T14:43:00Z / routed to Discussion-Bouncer
- Discussion-Bouncer / awaiting / 2026-12-19T14:43:50Z
- Discussion-Bouncer / stuck / 2026-12-19T14:44:42Z / routed to Discussion-Burler-Review
- Discussion-Burler-Review / stuck / 2026-12-19T14:52:02Z / routed to Discussion-Burler-Fix
- Discussion-Burler-Fix / stuck / 2026-12-19T14:55:45Z / routed to Discussion-Bouncer
- Discussion-Bouncer / awaiting / 2026-12-19T14:57:04Z
- Discussion-Bouncer / stuck / 2026-12-19T14:59:06Z / routed to Discussion-Burler-Review
- Discussion-Burler-Review / stuck / 2026-12-19T15:03:43Z / routed to Discussion-Burler-Fix
- Discussion-Burler-Fix / stuck / 2026-12-19T15:08:32Z / routed to Discussion-Bouncer
- Discussion-Bouncer / done / 2026-12-19T15:09:57Z
- Arras / done / 2026-12-19T15:10:28Z
- Preflight / done / 2026-12-19T15:10:32Z
- Record-Seed / done / 2026-12-19T15:10:38Z
- Ahead-Check / done / 2026-12-19T15:10:42Z
- Ahead-Await / done / 2026-12-19T15:10:47Z
- Drift-Baseline / skipped / 2026-12-19T15:10:51Z
- Parts-Write / skipped / 2026-12-19T15:10:53Z
- Parts-Plan-Write / skipped / 2026-12-19T15:11:02Z
- Plan-Write / done / 2026-12-19T15:39:07Z
- Plan-Bouncer / stuck / 2026-12-19T15:41:18Z / routed to Plan-Burler-Review
- Plan-Burler-Review / stuck / 2026-12-19T15:51:44Z / routed to Plan-Burler-Fix
- Plan-Burler-Fix / stuck / 2026-12-19T15:57:07Z / routed to Plan-Bouncer
- Plan-Bouncer / awaiting / 2026-12-19T15:58:14Z
- Plan-Bouncer / stuck / 2026-12-19T15:59:01Z / routed to Plan-Burler-Review
- Plan-Burler-Review / stuck / 2026-12-19T16:02:11Z / routed to Plan-Burler-Fix
- Plan-Burler-Fix / stuck / 2026-12-19T16:02:22Z / routed to Plan-Bouncer
- Plan-Bouncer / done / 2026-12-19T16:02:46Z
- Dependency-Await / done / 2026-12-19T16:02:57Z
- Drift-Await / skipped / 2026-12-19T16:03:02Z
- Drift-Expect / skipped / 2026-12-19T16:03:06Z
- Weave / stuck / 2026-12-19T20:04:32Z
