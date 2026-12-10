# Run tenter as its own binary around each agent spawn, built and shipped with lym

`tenter-wraps-each-agent` · Task · feature, shuttle, cli · draft

## Decision

The operator chose, 2026-12-10: tenter stays a standalone binary, and lym starts it around each agent session it spawns.
Only agents run inside tenter; the orch, the dobby and the gates run as today.

The operator chose, 2026-12-10: tenter ships with lym.
Lym pins tenter's Go module in `go.mod` and builds a `tenter` binary from that pin through its own `cmd/tenter`,
which imports only tenter's packages.
`update-plugins.sh` builds and installs both binaries from the same commit.
Moving to a new tenter release is a move of the pin in a lym run.

## Why

Mounting tenter as `lym tenter` lets lym reach tenter's processes:
lym's root persistent flags (`-v`, `--envelope`, `--json`, `-h`) change how `lym tenter` behaves compared with `tenter`,
and lym's package initialisers, such as `internal/logger` opening `LYM_LOG_FILE`, run in tenter's role processes before the restriction.
A separate binary removes both.
Building it from lym's pin keeps the two versions matched without a separate install.

## Change

- Remove the `lym tenter` mount and its section in `pattern/PATTERN-cli-cobra.md`.
- Add `cmd/tenter`, built from the pinned tenter module, and install it beside `lym` in `update-plugins.sh`.
- Lym starts each agent session through the installed `tenter`, with the agent's worktree as its area.
- A missing `tenter`, or one built from another pin than lym's, is refused at preflight, naming the fix.
