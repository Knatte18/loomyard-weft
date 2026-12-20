## Goal

```markdown
## Goal

The integration tests of `internal/driftcli` repeat the capture and compare cases of the engine.
`TestRunCapture` and `TestRunCompare` in `internal/driftengine` now hold those cases,
so cut the `driftcli` tests down to their wiring.

## Method

- Delete a `driftcli` case only when a `driftengine` test on the main branch proves the same rule.
- Keep what only the built verbs show, such as a detached capture outliving its caller
  and the end of a capture by a teardown.
- Delete helpers nothing uses after the cut.

## Done when

- No rule is left untested.
- The change description gives the package's test lines before and after.
- Every gate passes.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: converged; each finding below was fixed or disputed by the round's fixer, and no fresh reviewer has seen the result; the fixer report says which.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - check-findings-output-untested (class scope, severity MEDIUM, open in rounds 1)
  - failed-capture-refusal-untested (class scope, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
