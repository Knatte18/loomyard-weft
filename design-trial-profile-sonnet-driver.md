# Ship a driver profile: a Sonnet writer runs real-hub tests, Fable analyses after

`trial-profile-sonnet-driver` · Task · enhancement, profiles, darn, heddle

## What was seen (2026-12-07)

Research task `area-outside-needs-survey` ran its darn writer on Fable.
Most of its work drove real hubs through tier3 tests: it built a walk harness, ran shakedown calls and two walks, over two hours.
Fable is too costly and slow for driving tests; it pays for the analysis afterwards.
The shipped `research` profile has one writer for both kinds of work.

## Operator decision (2026-12-07)

Ship a new profile, `driver`, for work that runs things: trials, walks and test drives against a real hub.
Its writer is Sonnet, which drives the tests.
The analysis of what they recorded runs afterwards with Fable, as a step of its own.
Choosing the profile is the whole rule: no separate policy text on which model to use.
This ships with lym, not as one hub's rule.

## Work

- Ship the profile `driver` beside `research`, whose darn writer is Sonnet:
  it builds the harness, runs the calls and commits the raw records.
- Ship the analysis step with a Fable writer that reads the committed records and writes the report.
  Decide whether the profile chains the two in one task or the first run files the analysis as a follow-up task.
- `lym board profiles`, the profile docs and the board policy's profile list name `driver` beside `research`.
