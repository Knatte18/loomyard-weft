## Goal

```markdown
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
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - open-session-exports-state-home-into-pane-shell (class scope, severity MEDIUM, open in rounds 1)
  - supervisor-lym-state-home-wiring-untested (class design, severity MEDIUM, open in rounds 1)
  - tmuxkit-clearing-lym-state-home-untested (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
