# PATTERN.local.md rendered by heddle beside PATTERN.md

`pattern-local-heddle` · Note · feature, pattern, heddle

Depends on: [`pattern-at-anchor`](design-pattern-at-anchor.md)

## Idea

A repository's PATTERN rules are written only for lym's agents, yet a committed `PATTERN.md` and `pattern/` show in the repository that it is developed with LLMs,
and agents run by colleagues on other machines follow them only by chance.
Let a repository choose between two forms, both read by lym at the anchor:

- `PATTERN.md` and `pattern/`, committed with the repository, as today.
- `PATTERN.local.md`, rendered by heddle from the hub's own entries and added to git's `info/exclude`,
  as heddle's other rendered files such as `CLAUDE.local.md` are, so it never travels with the repository.

When both are there, lym reads both.

## Open questions for the Discussion

- How the local form holds what `pattern/` holds today: one rendered file, or a local directory beside it.
- How heddle stores PATTERN entries with the structure webster, the plan checks, patternlint and the bouncer read: entries, ids and checks.
- The move of an existing repository's committed PATTERN entries into heddle, loomyard's own `pattern/` included, by script.
- Which form wins where both define the same entry.
