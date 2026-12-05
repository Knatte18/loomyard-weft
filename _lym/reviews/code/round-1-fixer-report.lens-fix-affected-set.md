```yaml
lens: fix-affected-set
outcome: reported
```

No findings.

Both sets are covered. Every other site I found already names the triage agent.

- **F1:** the stencil's `waits` wording for a parked or `depends_on` refusal appears only at `contracts/stencils/beam/beam-template-triage-agent.md:53`, and that line now escalates.
- **F4:** the deciding-caller lists in `role-triage.md:49`, `hubevents/doc.go:26`, `hubevents/importance.go:25` and `:36`, `role-autonomy.md:39`, and `docs/overview.md:2222` already include the triage agent. The two `digest.go` sites (`digest.go:56` and `:127`) were the stale ones and now include it.

Findings I left unchecked: F2, F3, F5 and F6, because their premises are single sites, not sets.

Throwaway repositories created: none.

Tool calls:
1. One `grep` over the repository for both searches. My context held neither the refusal-wording twins nor the deciding-caller lists outside the edited files.
