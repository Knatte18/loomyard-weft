## Goal

```markdown
## Seen

In the run of `kde-window-placement-build`, Code-Review round 1 finding F26:
the `internal/machinecli` start tests hand-write a stand-in for `kwinplace.Spawn` and for OpenWindow's answer, which `PATTERN-test-stand-ins` forbids.
The plan's card 14 asked for that stand-in, and no opener exists that can answer placing true without a real Konsole.

## Idea

Drive the real `kwinplace.Spawn` from the machinecli tests through a recording wrapper that passes each call on,
in a tier1 test with a lymbin-built `lym` and a hub fixture, possibly rebuilt on `hubforge`.
Add a test opener that answers placing true without a real Konsole, then drop the hand-written stand-in.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - handoff-pid-not-pinned-per-window (class design, severity MEDIUM, open in rounds 1)
  - start-test-returns-before-placement-child-exits (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
