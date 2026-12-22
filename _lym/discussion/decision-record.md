## Goal

```markdown
Loomyard drops all tenting; a new tenter is designed in a repository of its own that knows nothing of Loomyard (operator, 2026-12-22).
This task removes the tent around code that lym runs.

## Remove

The wrap in a tent, and the grants, probes and settings that serve only it, around:

- gate tiers and build steps: `internal/gatecli`, `internal/gaterun`;
- a card's Verify lines: `internal/cardverify`, `internal/verifytree`;
- drift: `internal/driftengine`;
- the hardener's dev deploy: `internal/hardencli`;
- what each language needs in a tent: `internal/languageconfig`, `internal/langtable` (`tent.go`);
- the rename and format checks: `internal/sourceformat`, `internal/unusedimports`.

## Rules

- Delete; build nothing in its place. Each run keeps the command, environment, limits and output it has today with tenting off.
- A config key that serves only the wrap is retired the way lym retires other keys, so a hub that still sets it loads.
- In `internal/gatecli/farm.go`, leave the strand broker's use alone; another change takes it.
- Leave the wrap around LLM sessions, and `shuttle.tenting` itself, in place.
- Delete from `internal/tenting` only what this cut leaves unused. The rest goes later.
- Keep what protects without a tent, as `docs/research/llm-code-run-unconfined.md` lists it, `GOTOOLCHAIN=local` and `-mod=readonly` included.
- Delete the tests, docs, PATTERN entries, contracts and stencil passages that describe the removed part. Add no test that something is gone.
- Research records under `docs/research` and `docs/benchmarks` stay as they are.
- The removed code stays readable at the tag `before-tenting-removal`.

## Done when

The tree builds, its gates pass, and no code run of lym can enter a tent.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: converged; each finding below was fixed or disputed by the round's fixer, and no fresh reviewer has seen the result; the fixer report says which.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - tenting-inside-a-tent-standins-unused (class scope, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
