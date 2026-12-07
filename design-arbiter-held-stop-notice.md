# A stop the arbiter holds still reaches the orch

`arbiter-held-stop-notice` · Task · bug, arbiter, dobby, orch · running · Code-Burler-Review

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
