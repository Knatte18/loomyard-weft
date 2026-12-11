## Goal

```markdown
Today tenter is a standalone binary, and lym starts it around each agent session it spawns.

Idea: build tenter into the lym binary, used only around agent launch, as `lym tenter run <agent> ...`.
The rest of lym never runs inside tenter.

- Dispatch `tenter run` before cobra parses lym's root flags.
- Lym's package initialisers run in the short wrapper process before the restriction.
  Go opens files close-on-exec, so nothing should carry into the agent;
  a test checks that no open file or environment variable of lym's reaches the agent.
- One binary needs no separate install and no version match between lym and tenter.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: converged; each finding below was fixed or disputed by the round's fixer, and no fresh reviewer has seen the result; the fixer report says which.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - merge-danger-blast-radius-omits-code-runs (class consistency, severity MEDIUM, open in rounds 1)
  - template-tenting-comment-standalone-tenter (class consistency, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
