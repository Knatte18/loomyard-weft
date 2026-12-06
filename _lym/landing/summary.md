# Tighten heddle's shipped texts: same rules in fewer words

Each instruction text heddle ships is rewritten to state every rule it held before, in fewer words.
No rule changes meaning, and none is added or dropped.

## What changed

- `internal/heddleengine/board-policy.md` changed the most.
  Rules that said one thing in two places are merged:
  the orch's autonomy exceptions are one nested list, the research-task body requirements are one item,
  and the "set before the batten run starts" timing shared by the ladder profile and the regression scope is stated once.
  Restated reasons are cut: why a live-session note is useless, what `depends_on` shows on the board,
  and what a body lacks that Discussion supplies.
  Each rule those reasons supported stays.
  Section names stay, since rules cite them (`Tasks`, `Entries a run holds`).
- `glossary-core.md` and `glossary.md`: the preambles are shorter.
  A few term lines are reworded where a clause repeated itself (`intake agent`, `Weave`, `halts`, `full autonomy`, `parked run`).
  Every term, meaning and "Never:" list is unchanged.
- `shipped.json`: `lym-batching`, `lym-plan-edits-before-gate`, `lym-shell-directory` and `lym-notebooks` are rewritten.
  Overlapping bullets are merged, such as the two "read a file whole, or every span" bullets and the three "never" bullets.
  The headings `## Batch your calls`, `## Make every round of edits in this order` and `## What it covers` are unchanged,
  so the test that checks them still passes.
  No test checks any other phrase of these texts.

## Sizes

Bytes for the markdown files, characters of entry text for the JSON entries.

| Text | Before | After |
|---|---|---|
| `board-policy.md` | 8669 | 6890 |
| `glossary-core.md` | 2084 | 1950 |
| `glossary.md` | 6603 | 6391 |
| `lym-batching` | 981 | 813 |
| `lym-plan-edits-before-gate` | 1059 | 870 |
| `lym-shell-directory` | 298 | 225 |
| `lym-notebooks` | 668 | 619 |

## Design decisions

- No two rules in these texts contradict each other.
  One tension is kept as written: a darn task's `profile` is picked from `research`, `docs`, `solid` and `light`,
  while review rounds other than the default are set by putting a ladder profile (`speed`, `light`, `solid`, `wide`) in the same field.
  The text does not say which wins for a `research` or `docs` task that needs other review rounds.

## Merge danger

**Door:** two-way
**Blast radius:** heddle
