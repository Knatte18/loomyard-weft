# Give forks their parent's cache lifetime, so the first fork stops missing

`fork-cache-ttl-fix` · Task · enhancement, claude, shuttle · running · Code-Burler-Review

## Aim

Stop the first fork of every fan from writing its parent's whole context again, about $678 a week (12 % of spend),
as `docs/research/tokens/fork-cache-miss-2026-12-09/report.md` section 4 finds.

## The change

- Set `CLAUDE_CODE_SUBAGENT_PROMPT_CACHE_TTL` on the launch, resume and open lines to the role's own main-conversation lifetime,
  the one `CLAUDE_CODE_PROMPT_CACHE_TTL` gets (`claude.prompt_cache_ttl_roles`, else `claude.prompt_cache_ttl`),
  instead of the constant `subagentPromptCacheTTL` in `internal/shuttleengine/claudeengine/command.go`.
- Roles on one hour, such as `webster` and `orch`, keep one-hour forks.
- The one-hour lifetime exists so a fork's foreground `lym gate test` is not moved to the background after 180 seconds.
  The report names the five-minute roles whose forks ran gates: `weaver`, `code-burler-review`, `code-burler-fix` and `darn`'s subagents.
  For each, keep the gate call out of its forks, the narrower choice; move a role's main conversation to one hour only where its forks must run gates.
- Check `claude.keep_warm_cap` against each role's lifetime.
- Change the docs the report lists: the comments on `subagentPromptCacheTTLEnvKey` and `subagentPromptCacheTTL`,
  the claude engine's `doc.go` passage on the variable and the `keep_warm_cap` comment in `template.yaml`.
- Update the study's preamble and research index entry to `acted-on`.
