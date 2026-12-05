## Goal

```markdown
## Seen (operator, 2026-12-05)

lym works on a hub with an area and on a hub without one, and choosing between them is to be easy.

## Decision (operator, 2026-12-05)

One switch per hub, `area.enabled`, chooses: off by default now, and on by default once the area is ready.

## Idea

`lym beam start` and every other verb that boots a hub's tmux server read `area.enabled` from the hub's config:
on, the hub boots inside its area through the supervisor; off, it runs as it does today.
`lym config` shows and sets it like any hub key, and a change takes effect at the hub's next start, which the verb says.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 2: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-2-review.md; fixer report: _lym/reviews/code/round-2-fixer-report.md.
  - F1 (class consistency, severity BLOCKING, open in rounds 2)
  - F2 (class decision, severity MEDIUM, open in rounds 2)
  - F3 (class decision, severity MEDIUM, open in rounds 2)
  - F4 (class decision, severity LOW, open in rounds 2)
  - beam-start-does-not-boot-through-supervisor (class decision, severity MEDIUM, open in rounds 1, 2)
  - existing-area-hubs-silently-lose-area (class decision, severity MEDIUM, open in rounds 1, 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
