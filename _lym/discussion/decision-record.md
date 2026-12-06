## Goal

```markdown
## Operator request (2026-12-06)

While an arras run is at its Weave row, the runs overview (`lym batten overview`, `internal/battencli/overview.go`) should show much more about the Weaver's work:

- the number of batches;
- which cards each batch holds, and the number of cards;
- how long each batch, and each of its agents, has taken;
- the tokens each batch and agent has used.

## Work

Read what the Weaver and webster already record per batch (`weaverengine`, `websterengine`, `_lym/webster/state.json`) and the usage records lym keeps per session.
Draw those figures in the run's cell of the overview while Weave runs, and keep the finished batches' figures once they end.
Add no new recording where an existing record already holds the figure.
```

## Scope

## Decisions

### Added after Discussion (operator, 2026-12-06): Webster runs get the same overview

Decision: When a webster run is at its Weave row, the runs overview shows the same kind of figures as for the Weaver, drawn much alike: its batches, the cards of each batch and their number, the time and tokens of each batch and agent, and Merriam, webster's long-lived master session, with its own time and tokens.

Rationale: Operator, 2026-12-06, in chat.

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - summary-misstates-beam-status (class consistency, severity MEDIUM, open in rounds 1)
  - webster-fork-after-recovery-wrong-finisher (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
