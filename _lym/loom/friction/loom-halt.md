loom halted blocked at Weave

```
batch 11-broker-docs-pattern-tmux (cards 11-broker-docs-pattern-tmux) stopped: set gate.package_budget_exempt for github.com/Knatte18/loomyard/internal/creelcli with budget_sec 400 via lym config gate: TestSmokeTentedCallerReachesReedOnlyThroughTheBroker runs about 310s, since claude.keep_warm_cap accepts no value under 60s, and the tier2 package budget is 60s; plan directory /home/knatte/Code/loomyard-LYMHUB/tented-verbs-via-broker/_lym/plan; state file /home/knatte/Code/loomyard-LYMHUB/tented-verbs-via-broker/_lym/weaver/state.json; last report /home/knatte/Code/loomyard-LYMHUB/tented-verbs-via-broker/_lym/weaver/reports/11-broker-docs-pattern-tmux-a1.yaml; journal /home/knatte/Code/loomyard-LYMHUB/tented-verbs-via-broker/_lym/weaver/journal.md; decision record /home/knatte/Code/loomyard-LYMHUB/tented-verbs-via-broker/_lym/discussion/decision-record.md; way forward: fix what the stop names, then re-step the Weave row
```

producer: Weave
state: blocked
anomaly: escalation-to-human
history_entries: 25
trace_file: /home/knatte/Code/loomyard-LYMHUB/tented-verbs-via-broker/.lym/logs/trace-20261211T210125Z-20eadac146804f7e-3295826.log

history:
- Preflight / done / 2026-12-11T19:27:06Z
- Record-Seed / done / 2026-12-11T19:27:07Z
- Ahead-Check / done / 2026-12-11T19:27:54Z
- Ahead-Await / done / 2026-12-11T19:27:55Z
- Drift-Baseline / skipped / 2026-12-11T19:27:57Z
- Parts-Write / skipped / 2026-12-11T19:27:57Z
- Parts-Plan-Write / skipped / 2026-12-11T19:27:57Z
- Plan-Write / done / 2026-12-11T19:57:01Z
- Plan-Bouncer / stuck / 2026-12-11T19:57:25Z / routed to Plan-Burler-Review
- Plan-Burler-Review / stuck / 2026-12-11T20:05:26Z / routed to Plan-Burler-Fix
- Plan-Burler-Fix / stuck / 2026-12-11T20:09:39Z / routed to Plan-Bouncer
- Plan-Write / goto / 2026-12-11T20:09:49Z
- Plan-Write / done / 2026-12-11T20:19:51Z
- Plan-Bouncer / stuck / 2026-12-11T20:20:18Z / routed to Plan-Burler-Review
- Plan-Burler-Review / stuck / 2026-12-11T20:25:58Z / routed to Plan-Burler-Fix
- Plan-Burler-Fix / stuck / 2026-12-11T20:26:13Z / routed to Plan-Bouncer
- Plan-Bouncer / done / 2026-12-11T20:26:32Z
- Dependency-Await / reroute / 2026-12-11T20:55:31Z / routed to Plan-Burler-Review
- Plan-Burler-Review / stuck / 2026-12-11T20:58:15Z / routed to Plan-Burler-Fix
- Plan-Burler-Fix / stuck / 2026-12-11T21:00:29Z / routed to Plan-Bouncer
- Plan-Bouncer / done / 2026-12-11T21:01:14Z
- Dependency-Await / done / 2026-12-11T21:01:24Z
- Drift-Await / skipped / 2026-12-11T21:01:25Z
- Drift-Expect / skipped / 2026-12-11T21:01:26Z
- Weave / stuck / 2026-12-11T23:17:47Z
