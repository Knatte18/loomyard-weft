## Goal

```markdown
The change has the dobby nudge an agent and read its reply only before idle and row-overrun chases.
Every other stop still sends a piecer that nudges through its nudge verb and reads the creel journal for the reply:
the driver, arbiter, gate, verify and unsettled stalls.
The quiet run notice is partly covered since `autonomy-mail-noise` (687d73433):
while the dobby's nudge will take the idle stall, `runNotice` holds the quiet notice back from every piecer,
and the episode reaches a piecer through its stall once the nudge has gone unheeded.
Two ways to close the rest of the gap: bring the remaining stalls under nudgeFirst before offerPiecer,
or give the piecer's nudge verb (internal/dobbyengine/piecer.go, ActionPiecerNudge) a bounded wait that reads the reply and prints it.
The ruling on F3 in nudge-reply-read-by-lym left this work outside that run.

The arbiter of run nudge-reply-read-by-lym left this work outside the run when it ruled finding F3 of round 1 at Code-Bouncer: Accept the narrowing, option (a). The dobby's nudge-and-await before idle and row-overrun chases meets the entry's goal for the reported case, and the entry leaves the step's place open. The piecer's own nudge verb and the quiet run notice stay as they are in this run.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - nudge-wait-exceeds-foreground-ceiling (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
