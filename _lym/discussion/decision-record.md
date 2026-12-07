## Goal

```markdown
## What was seen (2026-12-07)

At `beam.autonomy: full`, a review escalation at a Code-Bouncer reached the orch as a `[run watch]` line,
forwarded by the autonomy module as a run-watch item, while the run's arbiter held the stop.
The orch acted on it, and `lym loom circling accept` and `continue` refused: the arbiter holds the stop until its deadline.
The arbiter then settled each stop itself and posted "Nothing to answer".
Seen on `sync-never-stops`, `trial-profile-sonnet-driver` and twice on `area-outside-needs-survey`.

## Operator decision (2026-12-07)

A stop the arbiter settles does not go to the orch.

## Idea

While an arbiter holds a stop, neither the run watch nor the autonomy module mails the orch about it.
The orch hears of the stop only when the arbiter hands it on or its deadline passes, and then with the arbiter's question.
The arbiter's "settled, nothing to answer" post is dropped too, or kept as a log line only.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - arbiter-hold-hub-reader-untested (class design, severity MEDIUM, open in rounds 1)
  - arbiter-hold-withholds-unsettled-stops (class design, severity MEDIUM, open in rounds 1)
  - run-watch-stop-start-moves-on-status-rewrite (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
