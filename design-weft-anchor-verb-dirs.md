# Weft-anchored session: lym verbs want different directories and the prompt does not say which

`weft-anchor-verb-dirs` · Task · bug, loom, lint, stencil, cwd · running · Code-Burler-Review

Imported from [issue #413](https://github.com/Knatte18/loomyard/issues/413).

## What happened

An agent's session was anchored at the weft worktree while the code lived in the sibling code worktree.
The lym verbs disagreed on which directory they run from:

- `lym creel post` refused from any directory but the session's anchor.
- `lym loom fmt` run from the weft refused the code files as outside the worktree.
- `lym loom lint-comments` run from the weft either refused the code files that way or linted the weft against a base it does not hold.

Running `lym loom fmt` and `lym loom lint-comments` through `env -C <code worktree>` worked.

## Why it is abnormal

Nothing in the agent's prompt says which verb wants which directory, so the agent learns it from refusals.

## What to do

Either let `lym loom fmt` and `lym loom lint-comments` resolve the code worktree from a weft anchor,
or state in the prompt which directory each verb runs from.
A refusal from these verbs could also name the directory to run from.

Provenance: task `ts-lossy-files`, note `Darn-Write.md`.
