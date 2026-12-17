# Refuse _lym and .lym at a worktree root that is not the anchor

`lym-dir-outside-anchor` · Task · bug, cwd, darn, shuttle · running · Code-Burler-Review

## What happened

In a hub whose anchor is a subdirectory of the repository (`src/csharp/NORCE.Models`), a darn writer wrote the change description to
`<worktree root>/_lym/landing/summary.md` instead of `<anchor>/_lym/landing/summary.md`, and committed it.
It removed the file three minutes later in a second commit.
The writer had carried the path in its own handoff as `_lym/landing/summary.md`,
and the next session, working from the repository root, wrote it there.

## Rule

`_lym` and `.lym` live only under the anchor.
When the worktree root is not the anchor, nothing may exist at `<root>/_lym` or `<root>/.lym`.

## What to build

- The shell guard refuses a write, a create or a move to `<root>/_lym` or `<root>/.lym` when the root is not the anchor,
  naming the anchor path as the way forward.
- A commit on a task branch that adds a path under `<root>/_lym` or `<root>/.lym` with the root not the anchor is refused before it lands,
  as a second guard for writes the shell guard cannot see.

How an agent learns its output paths is the task `row-output-paths-from-lym`; this task only guards.

## Tests

Extend the existing shell-guard and commit-guard tests with a hub whose anchor is a subdirectory; no new test file.
