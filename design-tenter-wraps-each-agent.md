# Run tenter as its own binary around each agent spawn

`tenter-wraps-each-agent` · Task · feature, shuttle, cli · draft

## Decision

The operator chose, 2026-12-10: tenter stays a standalone binary, and lym starts it around each agent session it spawns.
Only agents run inside tenter; the orch, the dobby and the gates run as today.

## Why

Mounting tenter as `lym tenter` lets lym reach tenter's processes:
lym's root persistent flags (`-v`, `--envelope`, `--json`, `-h`) change how `lym tenter` behaves compared with `tenter`,
and lym's package initialisers, such as `internal/logger` opening `LYM_LOG_FILE`, run in tenter's role processes before the restriction.
A separate binary removes both.

## Change

- Remove the `lym tenter` mount and its section in `pattern/PATTERN-cli-cobra.md`.
- Lym finds `tenter` on PATH, checks its version, and starts each agent session through it, with the agent's worktree as its area.
- A missing or too old `tenter` is refused at preflight, naming the fix.