## Goal

```markdown
## What was seen (2026-12-08)

During one triage the orch promoted eight notes to draft tasks, set each one's profile, chained two with `set-deps`,
and released all eight, within about two minutes.
The autonomy module sent a `draft-offer` forward for every one of those writes:
fifteen mails, two or three per task, the repeats naming the same forward file,
all stale by the time they arrived, since the orch was releasing the tasks.
The operator: the autonomy module is far too eager; one shared offer would do, it need not be sent at once,
and the orch was working the case (operator, 2026-12-08).

## Idea

- One offer per draft task, never one per write: a later write of the same draft updates the pending offer and sends nothing.
- Wait before offering: a draft is offered only once it has stood as a draft for a quiet window with no board write on it,
  so a draft the orch releases or edits within the window gets no offer.
- Batch: every draft due at the same time goes into one forward that lists them, not one forward each.
- Look for the same pattern in the module's other kinds (run-watch, report, intake) and apply the same calm where it fits.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 2: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-2-review.md; fixer report: _lym/reviews/code/round-2-fixer-report.md.
  - batch-only-covers-drafts-due-at-same-tick (class design, severity MEDIUM, open in rounds 1, 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r1-a929b2 -->
- Ruled by arbiter on 2026-12-08, on finding F4, at round 1 at Code-Bouncer of run autonomy-draft-offer-calm: Widen the batch (option b). Every waiting offer falls due together once no waiting offer has changed for offerQuietWindow. A cap of three windows on an offer's own wait stops a draft edited without end from starving the rest. At the cap, every waiting offer whose own wait has reached the window goes out in the one forward. Update the offerDrafts doc, doc.go and docs/overview.md where they describe the wait. Add a staggered-drafts case and a cap case to TestModule_OffersTheReleasableDraftTasksToTheOrchAtFull. The proof is the tier1 run over ./internal/autonomyengine.
<!-- /lym:ruling arbiter-r1-a929b2 -->
