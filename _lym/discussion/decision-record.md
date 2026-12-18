## Goal

```markdown
Two fixes in the burler fix half (`internal/burlerengine`).

## The guard instruction under a scoper that refuses it

Imported from [issue #482](https://github.com/Knatte18/loomyard/issues/482).

The `source` fix-scope rules (`fixScopeRules` in `internal/burlerengine/prompt.go`) tell every fixer
that green is a passing `lym gate test --guards` call.
`lym gate test` refuses `--guards` under any `gate.scoper` but `go`.
The rules add "Under a scoper that refuses `--guards`, run the call without it",
yet a fixer on a hub with scoper `none` still hit the refusal and reported it.

Render the rules by the hub's scoper, so a fixer under a scoper that refuses `--guards` is told a call without it.

## A design finding no fix round can build

Imported from [issue #483](https://github.com/Knatte18/loomyard/issues/483).

A fixer that gets a `design` finding it cannot resolve, such as one whose premise does not hold for this codebase
or whose fix is a redesign, has only `disputed` (on its two grounds) or `deferred`.
Only `decision`-class findings are routed to the run's parent for a ruling.
A carried finding deferred in two rounds in a row already escalates (`redeferredCarriedDetail`
in `internal/shedadapters/bouncerstalemate.go`),
but a finding deferred once can close with no ruling.

Give the fixer a way to hand such a finding and its reason to the run's parent, and record the parent's ruling.
Build it on the existing routing of `decision`-class findings and its rulings.

Evidence, quoted from the fixer's friction note:

> F1 asked for a port of a reference's hoisting limit as if it were a change at the string top, but the reference's limit lives in two extra cells of its banded solve and a PID-driven motor, which Models' chain has none of; no fix round can build that, and the finding class `design` gave no way to hand it to the parent but deferral.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - door-two-way-despite-to-parent-disposition (class consistency, severity MEDIUM, open in rounds 1)
  - handed-blocking-soft-cap-escalates-budget (class design, severity MEDIUM, open in rounds 1)
  - handed-finding-hold-lapses-after-one-round (class design, severity MEDIUM, open in rounds 1)
  - in-scope-texts-decision-class-only (class consistency, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
