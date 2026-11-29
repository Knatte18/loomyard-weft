## Goal

```markdown
Imported from [issue #305](https://github.com/Knatte18/loomyard/issues/305).

## What happened

During a plan fix round, the first `lym loom validate-plan` run passed in seconds.
A second run, after small edits to the plan, ran past 600 seconds.
Three further runs capped at 120 to 300 seconds failed to finish.
The machine's load average stood near 30, and one uncapped foreground run then passed.
The agent meanwhile bisected its own edits through `lym loom validate-plan --overlay`, though none of them was the cause.

## Why it is abnormal

A check that takes seconds took over ten minutes under load.
The verb prints nothing while it runs, so a slow run cannot be told from a hung one without reading `/proc`.
The agent spent its time looking for a fault in its own input.

## What to do

- Print progress on stderr, at least the name of the check running once a run passes a few seconds.
- Find which check scales so badly under load (a subprocess or a build or load of packages is a candidate, not verified) and bound or cache it.
- Say in the output when a check is waiting on a lock or a subprocess.

Provenance: task `fabric-core-push-origin`; notes `burler-plan-r3.md`.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - change-description-blast-radius-too-narrow (class consistency, severity MEDIUM, open in rounds 1)
  - stage-reporter-production-wiring-untested (class design, severity MEDIUM, open in rounds 1)
  - stage-reporter-timer-behaviour-untested (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
