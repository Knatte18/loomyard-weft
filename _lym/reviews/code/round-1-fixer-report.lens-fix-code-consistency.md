```yaml
lens: fix-code-consistency
outcome: reported
```

Task: fix-code-consistency check of the F1–F7 change set.

Finding sets left unchecked: none. I reran the F1 (held line, orch holds) and F5 (settlement table) searches. The other findings each name a single site, and F6's sibling doc is covered.

**LOW** — `docs/overview.md:1314` still gives "an orch's `held` line" as the example of another sender's knock-off.
- **Changed text:** F1 removed the orch's held line from `contracts/orchrole/orch-role.md` (`## Holding a run`, `## Reaching Slack`). It reworded the same example to "such as a held line" in `internal/dobbyengine/operatorposts.go:1` and `internal/dobbyengine/state.go:163`.
- **Evidence:** `docs/overview.md:1314` reads "It reminds the same way of each knock-off open on its runs, its own and those another sender posted to `SLACK`, such as an orch's `held` line, until the event that settles it." The role now tells the orch to report a hold only in its pane, so this twin of the two reworded comments is stale.

Tool calls:
1. `grep` for held-line and hold wording over `contracts/`, `PATTERN.md`, `docs/overview.md` and two package docs: my context had no search beyond the sites the fixer touched and the Go and contracts `[operator] held` grep.
2. `grep` for settlement table descriptions across the repo: my context had only the glossary entry and `glossary-core.md`.
3. `grep` of `internal/autonomyengine/doc.go` for hold and retry wording: the file was not in my context.

No throwaway repositories created.
