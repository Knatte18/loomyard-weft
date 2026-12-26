# Choose the tests of a change per language

In a hub of several languages, a computed, `--base` or `--card` `gate test` call gave every tier of another language than `gate.scoper`'s the whole tree.
A tier that named no `scoper` but counted another language's tests, such as a `pytest` tier in a Go hub, got Go directories and passed with no test run.

Each language of the listed tiers now derives its own scope through its row of `internal/langtable`, and each tier gets its own language's targets alone.
The code that chooses between languages names none of them.

For each changed file and language, the first rule that fits decides:

1. An inert file counts for no tier.
2. A file matching a tier's `gate.tiers.<tier>.input_paths` runs that tier whole.
3. A file the language's row can place narrows to the tests it reaches.
4. A source file of another hub language is skipped.
5. Any other file runs the tiers whole.

`docs/languages.md` holds the rules in full, including how a `--card` call on a Go tier departs from them.

Other changes:

- `input_paths` is a new tier key, for files a tier's tests read that no import shows.
- Each language row lists its `counters`.
  A tier with no `scoper` whose counter belongs to another row now runs whole on any non-inert change, and the call names the `scoper` to set.
  `covers` compares the language a tier's tests are of, so it can no longer join such a tier to a tier of `gate.scoper`'s language.
- Go's extras, such as the guard tests, `//lym:only` and the comment lint, are on when any tier is Go, whatever `gate.scoper` names, and act on Go tiers only.
- A repository with no code of one language gives only that language's tiers nothing to run.

## Landing

A key of scope `all` still runs tiers whole, and narrows (`diff_only`, `gate.risk.low_paths`, `--tier0-base`) only tiers of the row `gate.scoper` names.
In a narrowed tier's diff, another language's source that the row cannot place runs the tier whole instead of being skipped.
Only computed, `--base` and `--card` calls skip such a file, so landing still tests a change to it.

## Check by hand

- Confirm that a `gate.risk.low_paths` change in a hub of two languages narrows no tier of another row than `gate.scoper`'s,
  and that a narrowed tier runs whole on another language's source it cannot place (`narrowDiffOnlyTiers` in `internal/gatecli/scope.go`).
  The added tests cover this for `diff_only` and `--tier0-base`, not for `low_paths` in a hub of two languages.

## Merge danger

**Door:** two-way
**Blast radius:** gate
