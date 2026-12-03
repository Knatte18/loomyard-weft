# Claude subagent worktrees dirty the prime and look like orphan pairs

`claude-agent-worktrees` · Note · bug, dobby, fabric

## Seen (2026-12-03)

A Claude session in the prime spawned subagents with `isolation: "worktree"`.
Claude Code put their worktrees under the prime's `.claude/worktrees/` as locked git worktrees on branches `worktree-agent-<id>`.
Three things then went wrong:

- Land's deploy for `pacing-five-hour-only` refused the prime as dirty (`?? .claude/`),
  because the prime's `.git/info/exclude` names only `.claude/settings.local.json` and the board-policy skill.
  The orch added `/.claude/worktrees` to the exclude by hand to let the landing through.
- The dobby flagged each of them as an orphan pair and schedules their teardown, though they are no lym pairs.
- The upkeep gate's `TestCSharpFixtures_CompileWithDotnet` also compiled the fixture copies under each `.claude/worktrees/agent-*`,
  so a test that walks the prime's tree reads them as part of the repository.

## Idea

- lym writes `/.claude/worktrees` into the exclude it already keeps for the prime and every worktree.
- The dobby's orphan scan skips worktrees under `.claude/worktrees/`, or the session's Agent tool denies `isolation: "worktree"`,
  so subagents of lym sessions never make worktrees of their own.
  Denying it covers the test walk as well.
