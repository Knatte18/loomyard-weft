loom halted blocked at Weave

```
batch 10-shedengine-rig (cards 10-shedengine-rig) stopped: run `lym fabric merge-in main` in the test-cut-shed worktree (HEAD still lacks 09fd48822, which set the shedengine tier1 cost baseline), then re-run `lym gate test --gate card --card 10-shedengine-rig`; plan directory /home/knatte/Code/loomyard-LYMHUB/test-cut-shed/_lym/plan; state file /home/knatte/Code/loomyard-LYMHUB/test-cut-shed/_lym/weaver/state.json; last report /home/knatte/Code/loomyard-LYMHUB/test-cut-shed/_lym/weaver/reports/10-shedengine-rig-a2.yaml; journal /home/knatte/Code/loomyard-LYMHUB/test-cut-shed/_lym/weaver/journal.md; decision record /home/knatte/Code/loomyard-LYMHUB/test-cut-shed/_lym/discussion/decision-record.md; way forward: fix what the stop names, then re-step the Weave row
```

producer: Weave
state: blocked
anomaly: escalation-to-human
history_entries: 30
trace_file: /home/knatte/Code/loomyard-LYMHUB/test-cut-shed/.lym/logs/trace-20261219T172910Z-1cac5ce7ca3a47e1-3508264.log

history:
- Motif / done / 2026-12-19T14:30:54Z
- Discussion-Write / done / 2026-12-19T14:38:29Z
- Discussion-Bouncer / stuck / 2026-12-19T14:38:54Z / routed to Discussion-Burler-Review
- Discussion-Burler-Review / stuck / 2026-12-19T14:47:18Z / routed to Discussion-Burler-Fix
- Discussion-Burler-Fix / stuck / 2026-12-19T14:50:49Z / routed to Discussion-Bouncer
- Discussion-Bouncer / stuck / 2026-12-19T14:51:40Z / routed to Discussion-Burler-Review
- Discussion-Burler-Review / stuck / 2026-12-19T14:57:52Z / routed to Discussion-Burler-Fix
- Discussion-Burler-Fix / stuck / 2026-12-19T15:01:22Z / routed to Discussion-Bouncer
- Discussion-Bouncer / awaiting / 2026-12-19T15:02:19Z
- Discussion-Bouncer / done / 2026-12-19T15:03:05Z
- Arras / done / 2026-12-19T15:03:10Z
- Preflight / done / 2026-12-19T15:03:13Z
- Record-Seed / done / 2026-12-19T15:03:15Z
- Ahead-Check / done / 2026-12-19T15:03:17Z
- Ahead-Await / done / 2026-12-19T15:03:20Z
- Drift-Baseline / skipped / 2026-12-19T15:03:22Z
- Parts-Write / skipped / 2026-12-19T15:03:27Z
- Parts-Plan-Write / skipped / 2026-12-19T15:03:31Z
- Plan-Write / done / 2026-12-19T15:35:37Z
- Plan-Bouncer / stuck / 2026-12-19T15:36:14Z / routed to Plan-Burler-Review
- Plan-Burler-Review / stuck / 2026-12-19T15:48:21Z / routed to Plan-Burler-Fix
- Plan-Burler-Fix / stuck / 2026-12-19T15:54:46Z / routed to Plan-Bouncer
- Plan-Bouncer / stuck / 2026-12-19T15:55:26Z / routed to Plan-Burler-Review
- Plan-Burler-Review / stuck / 2026-12-19T16:04:07Z / routed to Plan-Burler-Fix
- Plan-Burler-Fix / stuck / 2026-12-19T16:08:11Z / routed to Plan-Bouncer
- Plan-Bouncer / done / 2026-12-19T16:09:20Z
- Dependency-Await / done / 2026-12-19T16:09:32Z
- Drift-Await / skipped / 2026-12-19T16:09:35Z
- Drift-Expect / skipped / 2026-12-19T16:09:38Z
- Weave / stuck / 2026-12-19T17:29:07Z / repeats 1, last at 2026-12-19T17:30:47Z
