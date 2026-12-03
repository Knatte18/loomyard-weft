```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of the F1 change set (`internal/configcli/doc.go`, commit 751ca92cd).

Checked, nothing to report: `internal/hubevents/doc.go`, `configchange.go`, `pattern/PATTERN-hub-events.md`, `internal/configcli/events.go` and `internal/hubreconcile/doc.go`/`events.go` agree with the new wording. The new text's default/worktree against machine/local split matches the code's `untracked` test.

Findings:

1. **LOW**: changed text `internal/configcli/doc.go:95`. The added line is 120 characters of text after `// `, which breaks the line-length convention (a line of 120 breaks the rule; 119 passes). Evidence: `grep -nE '^// .{120,}$' internal/configcli/doc.go` matches only line 95, `// An event of the machine or local layer carries no value, since those layers stay off git and the event record is pushed.` Splitting it into two shorter sentences or lines would meet the limit.

Throwaway repositories created: none.

Tool calls:
- A repo-wide grep for `ConfigChangeDrafts` and "event per key" wording, with context from `hubreconcile` and `configcli/events.go`: the parent's search showed only single-line value claims, and those sibling docs were not in context.
- A grep for over-long comment lines in `configcli/doc.go`: it confirms the length of the added line.
