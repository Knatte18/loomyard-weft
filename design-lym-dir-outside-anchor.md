# An agent writes _lym at the worktree root instead of the anchor

`lym-dir-outside-anchor` · Task · bug, cwd, darn, shuttle · draft

## What happened

In a hub whose anchor is a subdirectory of the repository (`src/csharp/NORCE.Models`), a darn writer wrote the change description to
`<worktree root>/_lym/landing/summary.md` instead of `<anchor>/_lym/landing/summary.md`, and committed it.
It removed the file three minutes later in a second commit.
The step gave the writer the absolute anchor path.
The writer cycled its context and wrote its own handoff (`.lym/scratch/handoff.md`),
which shortened the path to `_lym/landing/summary.md`.
The next session worked from the repository root, since the task moves documents there, and wrote the file at the root.

## Rule

`_lym` and `.lym` live only under the anchor.
When the worktree root is not the anchor, nothing may exist at `<root>/_lym` or `<root>/.lym`.

## What to build

- The shell guard refuses a write, a create or a move to `<root>/_lym` or `<root>/.lym` when the root is not the anchor,
  naming the anchor path as the way forward.
- A commit on a task branch that adds a path under `<root>/_lym` or `<root>/.lym` with the root not the anchor is refused before it lands,
  as a second guard for writes the shell guard cannot see.
- Every handoff an agent writes for itself keeps its output files' paths absolute and verbatim, as the step gave them:
  the handoff stencil says so, and the handoff check refuses a relative path to an output file.

## Tests

Extend the existing shell-guard and handoff tests with a hub whose anchor is a subdirectory; no new test file.
