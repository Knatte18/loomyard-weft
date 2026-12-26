## Goal

```markdown
## Seen

After the wake of 2026-12-26 09:30, no autonomy module mail reached an orch in the first minutes. The run relay sent all of it:

- The tenter orch got three mails in four minutes, and none asked for a step: branches "not yet on origin, owed since 22:06 (683m)", then "every branch is pushed", then a landing.
- The loomyard orch got two mails for one agent's question: the question, and the notice that the same agent ended its turn without its output files.

Earlier wakes show the same pairs, as on 2026-12-24 22:40 and 2026-12-25 07:42, beside mails that told of a farm that was not connected yet.

## Causes in the code

- `summarisePushes` in `internal/dobbyengine/pushsummary.go` holds `now.Sub(period.Since)` against the threshold. That is wall time, so a night asleep passes the threshold before the network is back and any pusher has run. Other clocks of the dobby use `pauserecord.AwakeSince` with the recorded sleeps. The all-clear then follows, since the warning was posted.
- When an answerer hands a question on, the relay mails the held-turn notice it kept for that agent ahead of the question (`internal/relayengine`). The question already says what the agent waits for.

## Idea

- Count the push summary's threshold in awake time, so a wake gives the pushers the whole threshold to catch up.
- Drop the kept held-turn notice when the question itself goes to the orch.
- Give the landing gate's "no verdict from the farm" post the same grace after a wake, since the gate retries by itself. Check first how the post is timed.

A question, a halt and a refused push still reach the orch at once.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - wake-hold-delays-refused-push (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
