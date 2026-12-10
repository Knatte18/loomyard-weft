# Run tenter as its own binary around each agent spawn, when it is installed

`tenter-wraps-each-agent` · Task · feature, shuttle, cli · starting · Worktree-Create

## Decision

The operator chose, 2026-12-10: tenter stays a standalone binary, installed on its own, and lym starts it around each agent session it spawns.
Only agents run inside tenter; the orch, the dobby and the gates run as today.
When no `tenter` is on PATH, lym launches the agent without it.

## Why

Mounting tenter as `lym tenter` lets lym reach tenter's processes:
lym's root persistent flags (`-v`, `--envelope`, `--json`, `-h`) change how `lym tenter` behaves compared with `tenter`,
and lym's package initialisers, such as `internal/logger` opening `LYM_LOG_FILE`, run in tenter's role processes before the restriction.
A separate binary removes both.

## Change

- Remove the `lym tenter` mount and its section in `pattern/PATTERN-cli-cobra.md`.
- Lym looks for `tenter` on PATH and starts each agent session through it, with the agent's worktree as its area.
- With no `tenter` on PATH, lym starts the agent as today.
