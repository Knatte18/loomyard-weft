## Goal

```markdown
## Seen

tenter tests escapes against a copy of lym's agent grants, `cli/testdata/lym-agent/grants.yaml` in Knatte18/tenter.
If lym's `_tenter/` config changes and that copy does not, tenter's tests prove the wrong policy.

## Idea

A lym test compares the grants lym writes for an agent with tenter's lym-agent test data at the tenter version in `go.mod`, and fails on any difference.
A change to lym's grants then goes with a matching change in tenter.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-11): Ship the lym-agent policy in the repo and test it against tenter's testdata

Decision: Option 1: track lym's lym-agent tenter policy in the repo beside internal/tenting, as the template an operator puts in _tenter/, and a test compares it semantically (parsed with tenter.ParsePolicy, comments ignored) with cli/testdata/lym-agent/grants.yaml of the tenter version in go.mod, from the module cache. No writer of _tenter/: lym never writes the operator's policy.

Rationale: lym writes no grants today, so the only thing tenter's escape tests can prove for lym is a policy lym ships; a writer of _tenter/ would cross the rule that only the operator writes it.

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - policy-compare-hand-listed-fields (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
