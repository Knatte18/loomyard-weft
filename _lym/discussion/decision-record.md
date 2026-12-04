## Goal

```markdown
## Seen (2026-12-03)

`farm-host-silent-local` (`3a2f0a419`) made a call that asks for the farm print why a `shared_build` tier stays local, but a `shared_build` tier still never runs on the farm.
A .NET hub's tiers all share one build today, so none of them reaches the farm; `docs/research/farm-dotnet-live-trial.md` names this open.

## Idea

Let a `shared_build` tier run on the farm: send the shared build's inputs with the tier and build once on the farm host, or send the built output.
Weigh it against the self-building tier the lym-csharp trial added, once `farm-dotnet-timing` gives figures.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 2: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-2-review.md; fixer report: _lym/reviews/code/round-2-fixer-report.md.
  - F1 (class decision, severity MEDIUM, open in rounds 2)
  - farm-build-per-run-not-once (class decision, severity MEDIUM, open in rounds 1, 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
