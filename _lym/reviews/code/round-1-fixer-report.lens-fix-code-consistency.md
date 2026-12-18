```yaml
lens: fix-code-consistency
outcome: reported
```

No findings, with one stale site left unchecked by the fix and low severity.

**LOW** — `internal/shuttleengine/claudeengine/template.yaml:28`. The `fallback_cap` comment still reads "the refusal names the counted sessions by kind". After the change the refusal names them by kind and by hub, plus worktree for a reservation. This is the same sentence as the `docs/reference/claude-accounts.md:187` and `doc.go:188` edits, and the fixer left this twin unedited. The template comment is what `lym config` shows the operator.

Sites I checked that agree with the change:
- The `accountreserve_test.go:192` substring match on "1 sessions run or are reserved" still holds.
- The `accountverbs.go` status lines still use `kindCountsText`, which is correct because they are not the refusal.
- `kindCounts` and `kindCountsText` still have callers.
- The `forecast_test.go` expected texts match the new format.

Reads, one call in all:
- One grep over the repo's Go, markdown and yaml files for the refusal text, the old phrasing and `fallback_from`. I ran it to find sibling mentions of the refusal that my context did not hold, such as the template comment and other tests.
