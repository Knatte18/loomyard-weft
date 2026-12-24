# Call the autonomy modes auto off, auto on and full auto

`auto-mode-names` · Task · enhancement, heddle, orch · draft

Depends on: [`repo-rewrite-scribe`](design-repo-rewrite-scribe.md)

## Aim

The names the operator reads for the autonomy modes say what each mode is.

## Operator decision (2026-12-24)

| Name | What it is |
|---|---|
| auto off | the auto button is off: `beam.autonomy` is `halts` |
| auto on | the auto button is on: `beam.autonomy` is `full` |
| full auto | auto on and the operator is away: the most automatic mode there is |

"Full auto" for the `full` level alone is misleading, since the orch still asks the operator while they are present.
There is no third level any more; the old `off` is gone.

## What to change

- lym's glossary, both the full one and the core list: the entries `autonomy`, `halts` and `full autonomy` take these names,
  and "full auto" and "auto full" are no longer given as names of the `full` level.
  `halts` no longer refuses "off" as a word for it.
- Every text that uses "full auto" or "full autonomy" for the `full` level: the orch role's files, `docs/overview.md`, help texts and messages.
  Say "auto on" where the level is meant, and "full auto" only where the operator is also away.
- Text the operator reads about the auto button says "auto on" and "auto off".

## What stays

- The config key `beam.autonomy`, its values `halts` and `full`, the `lym` verbs, the Go names and the PATTERN ids.
- What each mode does.
- The two buttons on the status bar, auto and away.
