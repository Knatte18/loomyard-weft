loom halted blocked at Weave

```
batch 03-results-file-seam stopped: weaver: read the batch template: stencilstore: stencil "weaver-template-batch" was written by lym build 9bad28ceb9b7536d2be7b24f1387900a650f9b2d, which is newer than the running build 07a2b723b0475265d394b78c6c0c211cfa79773b, and this process may not render it; way forward: restart the run's driver on the current lym binary, and update that binary first if it is older than the board; plan directory /home/knatte/Code/loomyard-LYMHUB/pytest-counter/_lym/plan; state file /home/knatte/Code/loomyard-LYMHUB/pytest-counter/_lym/weaver/state.json; last report /home/knatte/Code/loomyard-LYMHUB/pytest-counter/_lym/weaver/reports/03-results-file-seam-a1.yaml; journal /home/knatte/Code/loomyard-LYMHUB/pytest-counter/_lym/weaver/journal.md; decision record /home/knatte/Code/loomyard-LYMHUB/pytest-counter/_lym/discussion/decision-record.md; way forward: fix what the stop names, then re-step the Weave row
```

producer: Weave
state: blocked
anomaly: escalation-to-human
history_entries: 13
trace_file: /home/knatte/Code/loomyard-LYMHUB/pytest-counter/.lym/logs/trace-20261205T132435Z-8dfcb348dcb6e371-2871409.log

history:
- Preflight / done / 2026-12-05T13:12:21Z
- Record-Seed / done / 2026-12-05T13:12:22Z
- Ahead-Check / done / 2026-12-05T13:12:23Z
- Ahead-Await / done / 2026-12-05T13:12:24Z
- Drift-Baseline / skipped / 2026-12-05T13:12:26Z
- Parts-Write / skipped / 2026-12-05T13:12:26Z
- Parts-Plan-Write / skipped / 2026-12-05T13:12:26Z
- Plan-Write / done / 2026-12-05T13:24:33Z
- Plan-Bouncer / done / 2026-12-05T13:24:33Z
- Dependency-Await / done / 2026-12-05T13:24:35Z
- Drift-Await / skipped / 2026-12-05T13:24:36Z
- Drift-Expect / skipped / 2026-12-05T13:24:36Z
- Weave / stuck / 2026-12-05T14:35:14Z
