loom halted blocked at Weave

```
the plan-level verify stopped: every verify fixer is spent (3 ran) and the verify still does not pass. The verify command exited with code 1 and named no failing test. Full log: /home/knatte/Code/loomyard-LYMHUB/test-cut-landing-fabric/.lym/verify/verify-30.log; plan directory /home/knatte/Code/loomyard-LYMHUB/test-cut-landing-fabric/_lym/plan; state file /home/knatte/Code/loomyard-LYMHUB/test-cut-landing-fabric/_lym/weaver/state.json; last report /home/knatte/Code/loomyard-LYMHUB/test-cut-landing-fabric/_lym/weaver/reports/23-gitrepo-cut-a1.yaml; journal /home/knatte/Code/loomyard-LYMHUB/test-cut-landing-fabric/_lym/weaver/journal.md; decision record /home/knatte/Code/loomyard-LYMHUB/test-cut-landing-fabric/_lym/discussion/decision-record.md; way forward: fix what the stop names, then re-step the Weave row
```

producer: Weave
state: blocked
anomaly: escalation-to-human
history_entries: 32
trace_file: /home/knatte/Code/loomyard-LYMHUB/test-cut-landing-fabric/.lym/logs/trace-20261220T105203Z-1c31d588e3c960f2-3101274.log

history:
- Motif / done / 2026-12-19T17:45:07Z
- Discussion-Write / done / 2026-12-19T17:54:18Z
- Discussion-Bouncer / stuck / 2026-12-19T17:54:47Z / routed to Discussion-Burler-Review
- Discussion-Burler-Review / stuck / 2026-12-19T18:04:01Z / routed to Discussion-Burler-Fix
- Discussion-Burler-Fix / stuck / 2026-12-19T18:13:50Z / routed to Discussion-Bouncer
- Discussion-Bouncer / awaiting / 2026-12-19T18:14:56Z
- Discussion-Bouncer / stuck / 2026-12-19T18:17:27Z / routed to Discussion-Burler-Review
- Discussion-Burler-Review / stuck / 2026-12-19T18:24:34Z / routed to Discussion-Burler-Fix
- Discussion-Burler-Fix / stuck / 2026-12-19T18:27:59Z / routed to Discussion-Bouncer
- Discussion-Bouncer / awaiting / 2026-12-19T18:28:55Z
- Discussion-Bouncer / done / 2026-12-19T18:30:05Z
- Arras / done / 2026-12-19T18:30:07Z
- Preflight / done / 2026-12-19T18:30:09Z
- Record-Seed / done / 2026-12-19T18:30:11Z
- Ahead-Check / done / 2026-12-19T18:30:13Z
- Ahead-Await / done / 2026-12-19T18:30:14Z
- Drift-Baseline / skipped / 2026-12-19T18:30:16Z
- Parts-Write / skipped / 2026-12-19T18:30:18Z
- Parts-Plan-Write / skipped / 2026-12-19T18:30:19Z
- Plan-Write / done / 2026-12-19T18:56:04Z
- Plan-Bouncer / stuck / 2026-12-19T18:57:08Z / routed to Plan-Burler-Review
- Plan-Burler-Review / stuck / 2026-12-19T19:08:54Z / routed to Plan-Burler-Fix
- Plan-Burler-Fix / stuck / 2026-12-19T19:15:01Z / routed to Plan-Bouncer
- Plan-Bouncer / stuck / 2026-12-19T19:16:10Z / routed to Plan-Burler-Review
- Plan-Burler-Review / stuck / 2026-12-19T19:25:10Z / routed to Plan-Burler-Fix
- Plan-Burler-Fix / stuck / 2026-12-19T19:29:01Z / routed to Plan-Bouncer
- Plan-Bouncer / awaiting / 2026-12-19T19:30:06Z
- Plan-Bouncer / done / 2026-12-19T19:32:32Z
- Dependency-Await / done / 2026-12-19T19:32:42Z
- Drift-Await / skipped / 2026-12-19T19:32:44Z
- Drift-Expect / skipped / 2026-12-19T19:32:45Z
- Weave / stuck / 2026-12-20T10:51:58Z / repeats 1, last at 2026-12-20T10:56:17Z
