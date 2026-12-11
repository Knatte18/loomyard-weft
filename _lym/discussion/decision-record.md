## Goal

```markdown
## Seen

On 2026-12-11 a review escalation reached the orch five times after its round was already settled:
the orch's `lym loom circling accept` refused with "not awaiting", or the run-watch line named a halt the run had left.
The forward asked the orch to settle a round that something else settled first.

## Operator decision (2026-12-11)

The orch must not get such a forward at all.

## The change

- Before the autonomy module forwards a review escalation or a run-watch halt line to the orch, it reads the run's state again.
  When the round is no longer awaiting, or the run is no longer halted, it drops the item and forwards nothing.
- A forward that still races a settle and arrives late is answered by `circling accept` on a round already accepted with an ok
  that says the round is settled and needs nothing, in place of the not-awaiting refusal.

## Tests

One test of the forward with a run that left the awaiting state before the forward, expecting no item;
one of `circling accept` on an accepted round, expecting the settled answer.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - escalation-settled-check-ignores-stop-identity (class design, severity MEDIUM, open in rounds 1)
  - late-accept-walks-to-older-bouncer-row (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
