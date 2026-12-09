```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the proposals the fixer carried out for F1, F2 and F3.

Proposals checked: F1 (parameter plus gate-rule passage, with the doc narrowed for the no-board open), F2 (overview rewrite) and F3 (stencil comment).

**LOW** — `docs/overview.md` lines 810-812, the rewritten sentence "a role under one hour is told in its appended prompt to keep gate calls out of its subagents and forks".
- **Summary:** The sentence is unconditional, but an opened session in a hub with no board gets no appended prompt, so it is not told.
- **Evidence:** In `command.go` `OpenLaunch`, the `creelFlagDirForHook == ""` branch writes only the status-line settings and sets no `appendPromptPath`. The fixer's own new `doc.go` line says the same. The overview now claims a wider reach than `doc.go`.
- **Case:** An open session on an unmapped (5m) role in a hub with no board has forks on a 5-minute cache and no gate rule.
- **Cost:** This is a rare configuration, and `doc.go` already states the gap.

I found no defect in the other proposals:
- **F1:** `writeOpenFiles` has the one caller, which passes the resolved `promptCacheTTL`. The validated values are only `5m` and `1h`, so `!= oneHourPromptCacheTTL` matches the rule used in `subagentPassage`. The test expectation uses the literal trust sentence plus `subagentGateRule`, not the code under test's own composition. The red-check made the rows fail with the passage disabled.
- **F3:** The comment now matches the stencil header.

Tool calls made: none; my context already held every changed file and the gate output.
