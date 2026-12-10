# Deny unused agent types and the git status block outside the orch

Every Claude session but the orch's now launches with a smaller setup context.
Its session scope sets `includeGitInstructions` to false, so the system prompt carries no git status block,
and denies each agent type of a new `claude.session_scope.agents_off` list as an `Agent(<type>)` permission rule,
so the Agent tool lists none of them.
The shipped template lists `claude`, `claude-code-guide`, `Explore`, `Plan` and `statusline-setup`, which no run session used.
These are ranks 3 and 9 of the setup-context study, about 7.1k and 2.8k tokens per run;
a launch whose settings held both showed no git status block and an Agent listing without the denied types.

## What changes

- `internal/shuttleengine/claudeengine/scope.go`: `ScopeConfig` gains `AgentsOff`,
  and the scope document gains `includeGitInstructions` and `permissions.deny`, both set only for a session that is not the orch's.
  Claude Code joins the deny rules with the worktree's own, so the shared tool denies stay.
- `template.yaml` adds `claude.session_scope.agents_off` with the five types and names the new effects under `claude.session_scope.enabled`.
- The package doc and `docs/overview.md` describe the new scope keys.
- The study's preamble outcome and its entry in `docs/research/README.md` name ranks 3 and 9 as made.
- `scope_test.go` pins the new keys for each kind of session, and a row for a scope with an empty `agents_off`, which writes no `permissions`.

## Design decisions

- The two settings live in the per-session scope, beside auto-memory, rather than in the worktree's shared `.claude/settings.local.json`:
  the orch keeps every agent type and its git status block, and the shared file reaches every session of a worktree alike.
  Every non-orch session gets them, an opened board session included, the same split auto-memory already uses.
- The agent types are a config list, like `skills_off`, since `claude` is a type of the operator's own setup and not every hub has it;
  a denied type that a machine lacks does nothing.
- The Agent tool itself stays in every session, so every session keeps the same tool set.

## Merge danger

**Door:** two-way
**Blast radius:** claudeengine
