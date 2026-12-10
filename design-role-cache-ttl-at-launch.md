# Set each role's prompt-cache lifetime in its launch settings

`role-cache-ttl-at-launch` · Task · bug, claude, shuttle · starting · Worktree-Create

## Problem

The template gives `orch` and `webster` a one-hour prompt cache, and their launch lines set `CLAUDE_CODE_PROMPT_CACHE_TTL=1h`.
Claude Code ranks the `env` block of the user settings above the process environment,
so a user settings file that sets the variable overrides lym:
the orch has run on five minutes since 2026-11-07,
at about $81 a week in rewrites after waits (`docs/research/tokens/cache-ttl-2026-12-10/report.md`).

## Change

- Lym sets each launched role's cache lifetime in the `env` block of the per-launch settings file,
  which Claude Code ranks above the user settings, for every role it launches.
- The run checks once, from a live launch's transcript, that a user settings value of `5m` no longer wins.
- The orch's and webster's subagents take the same lifetime as their main session.
