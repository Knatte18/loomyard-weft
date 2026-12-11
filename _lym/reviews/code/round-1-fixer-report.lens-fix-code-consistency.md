```yaml
lens: fix-code-consistency
outcome: reported
```

No findings.

Lens: fix-code-consistency. I checked the sets behind the review's set-premise findings: F1's farm-rig markers and F3's droppable-notice sites.

- **F1:** The four named tests (the three in `internal/gatecli/farmrun_integration_linux_test.go` and the one in `internal/gatecli/farmpython_integration_linux_test.go`) now carry `parent-align finalize upkeep`. The only other `//lym:only parent-align finalize` markers outside `internal/gatecli` are `cmd/lym` guards (no farm rigs), which the fixed summary text correctly keeps as landing-only. The other farm tests in `internal/gatecli` (dotnet and umask) already carry `upkeep`.
- **F3:** Every droppable-notice description now names the finalize or adopt key: `internal/gatecli/report.go:51`, `internal/gatecli/doc.go:661`, `internal/gateslot/budgetrecord.go:44` and the PATTERN bullet. `internal/gatecli/budget.go:46` and `:61` already say so. `internal/gatecli/report.go:392` ("ran within the default budget") names no key, so it needs no change.
- **Other findings (F2, F4–F7):** each touches a single site, not a set.

Calls:
1. `grep` for `lym:only` across `internal/gatecli`: to rerun F1's marker set.
2. `grep` for droppable/exempt wording across `.go`, `.md` and `.yaml` files: to rerun F3's set. The same command also covered `finalize call` wording.
3. `grep` for `lym:only parent-align finalize` in `_test.go` files outside `cmd/lym`: to find any farm rig the review missed.
4. `grep` over `docs` and `contracts` for "one runs" or "two calls" upkeep wording (F5's twin): empty result.

No throwaway repositories created.
