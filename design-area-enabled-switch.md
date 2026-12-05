# One per-hub switch, area.enabled, chooses area or no area

`area-enabled-switch` · Task · feature, config, reed, cwd · running · Code-Burler-Review

## Seen (operator, 2026-12-05)

lym works on a hub with an area and on a hub without one, and choosing between them is to be easy.

## Decision (operator, 2026-12-05)

One switch per hub, `area.enabled`, chooses: off by default now, and on by default once the area is ready.

## Idea

`lym beam start` and every other verb that boots a hub's tmux server read `area.enabled` from the hub's config:
on, the hub boots inside its area through the supervisor; off, it runs as it does today.
`lym config` shows and sets it like any hub key, and a change takes effect at the hub's next start, which the verb says.
