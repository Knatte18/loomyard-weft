# Ship a trial profile: a Sonnet writer drives real-hub tests, Fable analyses after

`trial-profile-sonnet-driver` · Task · enhancement, profiles, darn, heddle

## What was seen (2026-12-07)

Research task `area-outside-needs-survey` ran its darn writer on Fable.
Most of its work drove real hubs through tier3 tests: it built a walk harness, ran shakedown calls and two walks, over two hours.
Fable is too costly and slow for driving tests; it pays for the analysis afterwards.
The shipped `research` profile has one writer for both kinds of work.

## Operator decision (2026-12-07)

Research that runs many tests against a real hub gets a Sonnet writer to drive them.
The analysis of what they recorded runs afterwards with Fable, as a step of its own.
This ships with lym, not as one hub's rule.

## Work

- Ship a profile for such work, beside `research`, whose darn writer is Sonnet:
  it builds the harness, runs the calls and commits the raw records.
- Ship the analysis step: a second research task with a Fable writer that reads the committed records and writes the report.
  Decide whether the first run files it as a follow-up for the orch to release, or the profile chains the two in one task.
- lym's shipped board policy names when to pick the new profile:
  a study, trial or survey that drives tests or runs against a real hub, as against a study of code or documents, which keeps `research`.
- `lym board profiles` and the profile docs list the new profile and its writer.
