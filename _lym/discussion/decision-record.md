## Goal

```markdown
## Seen (2026-12-05, full-piecer Code-Review F8)

The piecer runs on the haiku alias, and the orch rules keep Haiku workers under 100k context.
No model-spec parameter or config bounds the piecer's context: `internal/modelspec` resolves haiku with no context parameter.
The arbiter of `full-piecer` kept the haiku default as built:
the stencil's reading limit, the cold one-stop prompt and `beam.piecer_timeout_min` stand for the under-100k bound.

## Idea

Give a cold agent's launch a hard context cap, which the piecer sets below 100k, so the bound holds without the stencil.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-05): Wait for full-piecer, then build the whole entry

Decision: Option (a): wait until full-piecer lands on main (it is in Finalize), bring this branch up to main, then build the launch cap and the piecer's setting in this run.

Rationale: The two halves land as one change; full-piecer lands within the hour.

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - codex-compaction-fires-at-cap (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
