```yaml
lens: fix-consistency
outcome: reported
```

Task: check the fix change set for stale siblings and twin sites that now disagree with it.

**Findings**

1. **LOW** — the F2 change (`internal/shuttleengine/claudeengine/scope.go`, new `board-policy` override in `resolveSessionScope`) leaves the prose that states the scope rules out of date.
   - `internal/shuttleengine/claudeengine/template.yaml:22` and `docs/overview.md:748` both list what the scope turns off: the `skills_off` skills, plugins and memory. Neither says the `board-policy` project skill is now off in every session that doesn't preload it, and `skills_off` is not where that rule comes from.
   - `internal/shuttleengine/claudeengine/doc.go:339` explains that Claude Code honours `skillOverrides` only for a claude.ai skill, never a plugin's. It doesn't say that this fix depends on it also being honoured for a project skill. The review marked that as unverified, and `usersetup.go:264` does apply overrides to project skills, so the listing agrees. The doc's silence is the only gap.
   - A reader of the template or overview would not learn that `board-policy` is hidden by code rather than by `skills_off`.

No other disagreement found:
- The one other `.claude/skills` literal in code is `internal/fabricengine/template.yaml:3`. It is the embedded YAML default, which can't use the Go constant, and it matches the constant's value.
- The `.claude/skills` mentions in `internal/heddleengine/doc.go:32` and `pattern/PATTERN-heddle-instructions.md:37` are descriptive and still correct.
- No non-test file still names `ly:board-policy`, apart from the deliberate `RetiredBoardPolicySkill` constant and research notes under `docs/research`.
- `configreg.go:175` registers the reed rewrite with `RunsWithoutFile: true`.
- `configreg.go:151` keeps the agents row on `agentconfig.RenameBoardPolicySkill` with no `RunsWithoutFile`. That is consistent, since the agents rewrite reads no worktree files.

**Calls**
1. `grep` for `ly:board-policy` and `.claude/skills` across non-test files, to find stale names and twin literals that my context lacked.
2. `grep` for `skills_off` and `skillOverrides` in docs, YAML and `doc.go`, plus `RenameBoardPolicySkill` and the reed ID in non-test code, to find prose and registrations that restate the scope or rename rules.

I created no throwaway repositories.
