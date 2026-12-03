# Claude subagent worktrees dirty the prime and look like orphan pairs

`claude-agent-worktrees` · Task · bug, dobby, claude · running · Code-Burler-Review

## Seen (2026-12-03)

A Claude session in the prime spawned subagents with `isolation: "worktree"`.
Claude Code put their worktrees under the prime's `.claude/worktrees/` as locked git worktrees on branches `worktree-agent-<id>`.
Three things then went wrong:

- Land's deploy for `pacing-five-hour-only` refused the prime as dirty (`?? .claude/`),
  because the prime's `.git/info/exclude` names only `.claude/settings.local.json` and the board-policy skill.
  The orch added `/.claude/worktrees` to the exclude by hand to let the landing through.
- The dobby flagged each of them as an orphan pair and schedules their teardown, though they are no lym pairs.
- Tests that walk the prime's tree read the worktrees' copies as part of the repository:
  the upkeep gate's `TestCSharpFixtures_CompileWithDotnet` compiled their fixture copies,
  and `TestDriverChoiceSingleSiteInvariant_OnlyLoomcliReadsTheSeedDriverField` in `internal/loomcli` failed on their copies of `battencli` and `loomcli`.

## Decision (orch, on the operator's go-ahead, 2026-12-03)

The fix stays out of fabric, where the fabric-core chain is running.

- Sessions lym launches cannot make Claude agent worktrees:
  the settings lym writes for its Claude sessions deny the Agent tool's `isolation: "worktree"`,
  so a subagent of a lym session works in its parent's worktree.
- The dobby's orphan scan skips worktrees under `.claude/worktrees/`, so one made by hand is never torn down as a lym pair.
- `docs/` states both rules.
