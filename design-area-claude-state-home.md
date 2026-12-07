# An area Claude session gets its own state home without moving lym state

`area-claude-state-home` · Task · enhancement, reed · starting · Worktree-Create

Depends on: [`area-shell-bashrc`](design-area-shell-bashrc.md)

## What was seen (2026-12-07)

The configured area grant list (task `area-shell-bashrc`) was to ship a default giving an area's Claude Code session
a state home under the hub's area directory, since Claude cannot create `~/.local/state/claude` inside the area.
Claude finds that directory through `XDG_STATE_HOME`, and lym inside the area resolves its own per-user state
(hub registry, claude-accounts) from the same variable.
Setting it on a Claude session would move lym's state for every lym call Claude's tools run, so the default was left out.

## Design

The confinement kernel is moving to its own module, tenter, which sets no environment variable;
tenter's design (its decision D7) leaves Claude's state home on lym's side.

- lym points Claude's state home at a per-hub directory through a setting only Claude's process sees.
- lym's own state lookup ignores that setting, for example by lym preferring a `LYM_*` state variable,
  kept in the area environment, over `XDG_STATE_HOME`.
- lym's area grant list gains a write grant on that per-hub directory,
  which tenter later takes from lym's grant list as it is.
