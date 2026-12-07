# An area Claude session gets its own state home without moving lym state

`area-claude-state-home` · Task · enhancement, reed · draft

Depends on: [`area-shell-bashrc`](design-area-shell-bashrc.md)

## What was seen (2026-12-07)

The configured area grant list (task `area-shell-bashrc`) was to ship a default giving an area's Claude Code session
a state home under the hub's area directory, since Claude cannot create `~/.local/state/claude` inside the area.
Claude finds that directory through `XDG_STATE_HOME`, and lym inside the area resolves its own per-user state
(hub registry, claude-accounts) from the same variable.
Setting it on a Claude session would move lym's state for every lym call Claude's tools run, so the default was left out.

## Idea

Give an area's Claude session its own state home without moving lym's:
either lym inside an area resolves its state dir without `XDG_STATE_HOME`,
or the grant uses a Claude-specific setting, then ship it as an entry of the area grant list.
