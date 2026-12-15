loom halted blocked at Weave

```
the plan-level verify stopped: Weaver hands this failure to a verify fixer, which fixes it and commits; Weaver then runs the verify again. Verify gate failed (evaluation 2; the session may be re-prompted 2 time(s)). Failing identities: - github.com/Knatte18/loomyard/internal/tenting.TestAgentPolicy_MatchesTenterLymAgentTestData (...nternal/tenting/agentpolicy_test.go:66: section grants of agentpolicy/grants.yaml = { "account": { "Kind": "path", "Path": "${account_dir}", "Access": [ "read", "write" ], Full log: /home/knatte/Code/loomyard-LYMHUB/peer-link-core/.lym/verify/verify-19.log No recorded card touched a failing package.; plan directory /home/knatte/Code/loomyard-LYMHUB/peer-link-core/_lym/plan; state file /home/knatte/Code/loomyard-LYMHUB/peer-link-core/_lym/weaver/state.json; last report /home/knatte/Code/loomyard-LYMHUB/peer-link-core/_lym/weaver/reports/10-peer-link-acceptance-a1.yaml; journal /home/knatte/Code/loomyard-LYMHUB/peer-link-core/_lym/weaver/journal.md; decision record /home/knatte/Code/loomyard-LYMHUB/peer-link-core/_lym/discussion/decision-record.md; way forward: fix what the stop names, then re-step the Weave row
```

producer: Weave
state: blocked
anomaly: escalation-to-human
history_entries: 19
trace_file: /home/knatte/Code/loomyard-LYMHUB/peer-link-core/.lym/logs/trace-20261215T174626Z-3d5b68a08c6fed33-3075256.log

history:
- Preflight / done / 2026-12-15T15:37:44Z
- Record-Seed / done / 2026-12-15T15:37:45Z
- Ahead-Check / done / 2026-12-15T15:37:47Z
- Ahead-Await / done / 2026-12-15T15:37:49Z
- Drift-Baseline / skipped / 2026-12-15T15:37:51Z
- Parts-Write / skipped / 2026-12-15T15:37:52Z
- Parts-Plan-Write / skipped / 2026-12-15T15:37:53Z
- Plan-Write / done / 2026-12-15T15:59:29Z
- Plan-Bouncer / stuck / 2026-12-15T15:59:51Z / routed to Plan-Burler-Review
- Plan-Burler-Review / stuck / 2026-12-15T16:07:25Z / routed to Plan-Burler-Fix
- Plan-Burler-Fix / stuck / 2026-12-15T16:13:49Z / routed to Plan-Bouncer
- Plan-Bouncer / stuck / 2026-12-15T16:14:16Z / routed to Plan-Burler-Review
- Plan-Burler-Review / stuck / 2026-12-15T16:19:55Z / routed to Plan-Burler-Fix
- Plan-Burler-Fix / stuck / 2026-12-15T16:21:31Z / routed to Plan-Bouncer
- Plan-Bouncer / done / 2026-12-15T16:22:13Z
- Dependency-Await / done / 2026-12-15T16:22:22Z
- Drift-Await / skipped / 2026-12-15T16:22:24Z
- Drift-Expect / skipped / 2026-12-15T16:22:25Z
- Weave / stuck / 2026-12-15T17:46:24Z / repeats 1, last at 2026-12-15T17:53:21Z
