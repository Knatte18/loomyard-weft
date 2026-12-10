# Open task worktrees in VS Code restricted mode

`vscode-restricted` · Task · bug, ide · starting · Worktree-Create

## Why

The study `docs/research/llm-code-run-unconfined.md` (path 15):
lym starts VS Code on a task worktree, outside every tent.
Once the folder is trusted, VS Code runs `.vscode/tasks.json` tasks marked `runOn: folderOpen`
and applies workspace settings, files an agent can rewrite.

## What to build

Open task worktrees in VS Code's restricted mode, never marking them trusted (`ideengine`, `vscode`).
The prime and Bolt keep today's behaviour.
