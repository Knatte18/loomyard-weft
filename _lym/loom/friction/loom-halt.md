loom halted blocked at Weave

```
batch 06-retire-board-server (cards 06-retire-board-server) stopped: the card gate names the deleted ./internal/boardserve as a tier0 package and fails with directory not found; drop that package from the card's gate package list, or run the plan-level verify, since no source change clears it; plan directory /home/knatte/Code/loomyard-LYMHUB/hub-view-board-cost/_lym/plan; state file /home/knatte/Code/loomyard-LYMHUB/hub-view-board-cost/_lym/weaver/state.json; last report /home/knatte/Code/loomyard-LYMHUB/hub-view-board-cost/_lym/weaver/reports/06-retire-board-server-a1.yaml; journal /home/knatte/Code/loomyard-LYMHUB/hub-view-board-cost/_lym/weaver/journal.md; decision record /home/knatte/Code/loomyard-LYMHUB/hub-view-board-cost/_lym/discussion/decision-record.md; way forward: fix what the stop names, then re-step the Weave row
```

producer: Weave
state: blocked
anomaly: escalation-to-human
history_entries: 16
trace_file: /home/knatte/Code/loomyard-LYMHUB/hub-view-board-cost/.lym/logs/trace-20261215T072250Z-70df15ab422df348-980334.log

history:
- Preflight / done / 2026-12-15T06:51:05Z
- Record-Seed / done / 2026-12-15T06:51:06Z
- Ahead-Check / done / 2026-12-15T06:51:06Z
- Ahead-Await / done / 2026-12-15T06:51:07Z
- Drift-Baseline / skipped / 2026-12-15T06:51:17Z
- Parts-Write / skipped / 2026-12-15T06:51:17Z
- Parts-Plan-Write / skipped / 2026-12-15T06:51:17Z
- Plan-Write / done / 2026-12-15T07:11:00Z
- Plan-Bouncer / stuck / 2026-12-15T07:11:18Z / routed to Plan-Burler-Review
- Plan-Burler-Review / stuck / 2026-12-15T07:20:25Z / routed to Plan-Burler-Fix
- Plan-Burler-Fix / stuck / 2026-12-15T07:22:22Z / routed to Plan-Bouncer
- Plan-Bouncer / done / 2026-12-15T07:22:40Z
- Dependency-Await / done / 2026-12-15T07:22:50Z
- Drift-Await / skipped / 2026-12-15T07:22:50Z
- Drift-Expect / skipped / 2026-12-15T07:22:51Z
- Weave / stuck / 2026-12-15T08:12:03Z
