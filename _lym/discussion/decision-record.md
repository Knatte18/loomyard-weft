## Goal

```markdown
Imported from [issue #412](https://github.com/Knatte18/loomyard/issues/412).

A review segment escalated to the parent with cause decision, one MEDIUM finding (F1) and no BLOCKING finding. The parent had already ruled on F1 by mail to the run's fixer, and the fixer committed that ruling before the escalation was read. The parent then ran 'lym loom circling accept <slug>', which was refused: 'the run's arbiter holds the stop at Code-Bouncer (attempt 1, until <deadline>)', with the deadline about 30 minutes later. 'circling continue' is refused the same way.

The run sits idle for up to the arbiter's deadline although the parent, who outranks the arbiter for this stop, has a settled answer.

Proposal, either of:
- the parent's circling accept or continue overrides the arbiter's hold, ending the arbiter's attempt; or
- the arbiter checks first whether the findings it would judge are already settled on the branch, and hands on at once when they are.

Seen on a darn run (profile solid) under autonomy true.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - arbiter-conclusion-withdraws-fresh-decision (class design, severity MEDIUM, open in rounds 1)
  - no-test-overridden-handon-keeps-decision (class design, severity MEDIUM, open in rounds 1)
  - orch-reads-overridden-handon-as-fault (class consistency, severity MEDIUM, open in rounds 1)
  - orch-text-says-circling-refuses-under-hold (class scope, severity MEDIUM, open in rounds 1)
  - strandless-marker-arbiter-runs-on (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
