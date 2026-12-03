# Deny Claude subagent worktrees and skip them in the orphan scan

A Claude Code subagent launched with the Agent tool's `isolation: "worktree"` gets a locked git worktree under the session's `.claude/worktrees/`, on a branch `worktree-agent-<id>`.
Made in the prime, such worktrees broke three things:
the prime read as dirty (`?? .claude/`) and a deploy refused it;
the dobby listed each one as an orphan pair and scheduled its teardown;
and tests that walk the prime's tree read the worktrees' copies of the code as part of the repository.

The fix leaves fabric alone.

## What changes

- **Claude settings deny the worktree isolation.**
  Every settings document the Claude engine writes, in every run mode, carries a `PreToolUse` hook matching `Agent`.
  It denies a call whose input sets `isolation: "worktree"` and steers the model to call again without it, so the subagent works in the session's own worktree.
  Any other Agent call runs, a fork included.
  The hook greps the payload for the field as a JSON key, so a prompt that only quotes the field inside its text is not denied.
- **The launch manifest lists the deny** as the guard `agent-worktree-deny`, keyed to the Claude engine.
  The field belongs to Claude Code's Agent tool and no other engine has it, so the engine-parity comparison lists the item and never asks Codex for it.
  `pattern/PATTERN-engine-parity.md` records this.
- **The dobby's orphan scan skips Claude Code's worktrees.**
  `battencli.DobbyOrphans` leaves out every worktree directly under a `.claude/worktrees/` directory,
  so a worktree made by hand, or by a session lym did not launch, is never torn down as a pair.
- **Docs:** `docs/overview.md` states both rules where it describes the Claude engine's guardrails,
  and the `dobbyengine` and `claudeengine` package docs follow.

## Design decisions

- The deny is a hook rather than a permission rule, since Claude Code's permission rules match an agent type and not a tool input field.
- The deny has no system-prompt notice: its steer tells the model what to do on the one call that hits it.
- The skip matches the worktree's parent directory, not a branch name, since the decision names the directory, and Claude Code's branch naming is its own.
- The prime's `.git/info/exclude` gains no `/.claude/worktrees` line: the exclude is fabric's, and the deny keeps lym's sessions from making the directory.

## Tests

- `TestAgentWorktreeDeny_RefusesOnlyACallAskingForItsOwnWorktree` runs the settings' Agent hook under `sh`: a call with worktree isolation is denied; one with none, or whose prompt quotes the field, runs.
  It fails before the fix, which installed no Agent hook.
- `TestDobbyOrphans_ListsOnlyAPairNoBoardEntryAndNoRunDirectoryNames` adds a Claude Code worktree under the prime's `.claude/worktrees/`, and still wants the one orphan pair alone.
  Before the fix the scan listed `agent-1` as well.
- The settings golden, the deny-count matrix and the Agent-entry check now expect the one Agent entry; the manifest test expects the engine-keyed guard.

## Merge danger

**Door:** two-way
**Blast radius:** claude
