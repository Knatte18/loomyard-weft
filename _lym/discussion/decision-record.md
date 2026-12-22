## Goal

```markdown
Two faults in what lym records about its own sessions, both found in the 5.6 model benches on 2026-12-22.

# Prices of the 5.6 models

## What was seen

lym turns a session's tokens into dollars with the prices in `internal/shuttleengine/claudeengine/pricing.go`.
They have no row for `claude-opus-5-6` or `claude-sonnet-5-6`, although the `opus` and `sonnet` aliases already run those models.
The `claude-sonnet-5-5` row gives a cache read as 0.20 dollars per million tokens, and Anthropic's price page says 0.10.

The two 5.6 bench reports had to compute their costs from the price page by hand.

## Idea

Add rows for the two 5.6 models and correct the Sonnet 5.5 cache read, each checked against Anthropic's price page.
Prices read on 2026-12-22, in dollars per million tokens:

| Model | Input | 1-hour cache write | Cache read | Output |
| --- | --- | --- | --- | --- |
| Opus 5.6 | 4 | 8 | 0.20 | 20 |
| Sonnet 5.6 | 2 | 4 | 0.10 | 10 |

A model without a price should also show up as a visible warning where costs are reported,
since a new model arrives through an alias with no change here.

# Session spans

## What was seen

Two faults in how a session's expected length and span are recorded, both on `main` at `528af50ab`.
A review in the Opus 5.6 bench found them, and its judge confirmed them:

- The runner built in `internal/webstercli/wiring.go` sets no launch estimate and records no span,
  so webster's sessions are missing from what the estimates are made of.
- A resumed session's span starts at its resume, since `internal/shuttleengine/run.go` stamps `CreatedAt` anew.
  The span then leaves out the time before the resume, and the estimate comes out too short.

## Idea

Give webster's runner the same launch estimate and span recording as the other runners.
Keep the first `CreatedAt` of a session when it is resumed.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - resume-without-run-dir-loses-first-start (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
