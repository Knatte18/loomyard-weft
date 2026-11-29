## Goal

```markdown
## Seen

In the run of `autonomy-unattended-level`, Code-Review round 1 finding F7:
the halt notices loom and batten post through `NotifyParentHalt` and `NotifyRunFromHalt` stamp a run's autonomy through `hubgeom.Autonomy`, which drops the refusal.
The orch hears of a refused `beam.autonomy` value only when the dobby builds one of its own stamped mails about the run.
Under `beam.run_watch` off, a run whose halts come only from loom or batten is stamped `false`, and its refusal is never posted.

## Idea

The dobby checks each listed run's `beam.autonomy` value on its own tick, whether or not it posts a mail,
and posts a refusal through the same `runAutonomyStamps` episode, so a mistyped level never passes unseen.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - failed-refusal-post-warns-every-tick (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
