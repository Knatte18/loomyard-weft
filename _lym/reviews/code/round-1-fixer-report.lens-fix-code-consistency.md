```yaml
lens: fix-code-consistency
outcome: reported
```

Task: fix-code-consistency check of the F1–F4 change set.

Sets left unchecked: none. I searched for F1, F4 and the summary only within what my context already held, and ran repository searches for the F2 and F3 sets.

**LOW: `SubagentRole` role-less case (`internal/shedrun/usage.go`, new sentence "A session with no role gives "fork" or "subagent".")**

- **Summary:** other descriptions of the fork role still give only the "session's role plus suffix" rule, which no longer holds for a session with no role.
- **Evidence:**
  - `internal/reportengine/doc.go:193`: "the session's role with "-fork", or "-subagent" for a fresh subagent"
  - `docs/overview.md:1079`: "the session's role with `-fork` or `-subagent`"
  - The `lym report cost` help in `internal/reportcli/cost.go:36`, the `RecordSessionUsage` doc at `internal/shedadapters/sessionusage.go:39` and `_lym/landing/summary.md` say the same.
- **Weight:** this is minor. The review asked only for the sentence on `SubagentRole`, and leaving the general statements as they are is defensible.

Nothing else to report:

- **F2:** the model and models-list searches found no other statement of the record's model rule outside the `RecordSessionUsage` doc, which was updated.
- **F3:** the search showed no code that matches on the `-fork` or `-subagent` suffix, and the existing tests use non-empty roles.

Tool calls:

1. `git grep` for the record model rule, with a `:!_lym` exclude. It failed on the pathspec; my context had no repository-wide search for this.
2. `git grep` for fork role names, with the same exclude. It failed the same way.
3. `git grep` for both sets over `*.go` and `*.md`. My context lacked the doc mentions; the output was too large, and I saw only its preview.
4. A narrower `git grep` over `internal`, `docs` and `cmd`, to get the full list.
