# Ship a driver profile: research with a Sonnet writer

`trial-profile-sonnet-driver` · Task · enhancement, profiles, darn, heddle · running · Code-Burler-Review

## What was seen (2026-12-07)

Research task `area-outside-needs-survey` ran its darn writer on Fable.
Most of its work drove real hubs through tier3 tests: it built a walk harness, ran shakedown calls and two walks, over two hours.
Fable is too costly and slow for driving tests.

## Operator decision (2026-12-07)

Ship a new profile, `driver`, for work that runs things: trials, walks and test drives against a real hub.
It is the `research` profile with a Sonnet writer, as `docs` already has: `report_dir` `docs/research`, drift off,
the same review bounds, and `darn.writer` `sonnet[medium]`.
A driver run writes its own report of what it ran and recorded.
Any analysis afterwards is an ordinary darn task with the `research` profile and its default writer.

## Work

- Ship the profile `driver` in lym's shipped profiles, beside `research`.
- `lym board profiles`, the profile docs and the board policy's profile list name `driver` and what it is for.
