# Reconcile walk renames older account values to letters

Account settings now take `auto` or a hub letter.
An older build wrote `default` and account numbers, which still load:
`default` reads as `auto`, and a number from 1 to 26 reads as the letter at that position.
This change makes `hubreconcile`'s walk rewrite those stored values so they say what they mean.

## What the walk does

The rename runs on every walk with no marker, through the value-rename step that already renames retired `beam.pull_request` and `beam.autonomy` values:

- **Worktree `beam.yaml`.**
  Each walked worktree's own tracked `beam.yaml` has `beam.account` and `beam.task_account` renamed:
  `default` becomes `auto`, and a number from 1 to 26 (a YAML integer or text) becomes its letter.
  The file is committed with that worktree's reconcile, as the other renames are.
- **Board entries.**
  Every entry's `account` field is renamed the same way, in the same board write as the `run_settings` carry.
  `boardengine.RewriteRunSettings` became `RewriteEntrySettings`:
  it hands over each entry's `run_settings` and `account` together,
  and visits an entry that holds only an `account` field, which the old function passed over.
- **The hub's letter list.**
  On a hub that sets `claude.account_letters`, the hub-wide write first adds every letter those renames will write that the list lacks.
  It reads the letters from the board's entries and each listed worktree's own `beam.yaml`,
  and commits the widened list with the hub-wide commit, so it lands before any entry or worktree is renamed to that letter.
- **Held renames.**
  A rename whose letter the list still lacks stays as it is.
  This happens when the hub-wide write is skipped, for example while the board's remote is unreachable.
  The legacy value keeps loading as before, and the walk reports itself skipped,
  so the build stamp stays stale and a later walk retries.
  A number above 26 has no letter and is never renamed.

No machine file is read or written: `claude.account_numbers` and the local `beam.yaml` layer are untouched.

## Design decisions

- The rename helpers live in `dobbyengine` (`accountrename.go`):
  `RenameEntryAccount`, `RenamedAccountLetters` and the `AccountLetterList` type.
  `RenameWorktreeValues` takes the hub's list and reports `held`.
  `hubreconcile` reads and widens the list through `configengine`, using the `claude` module's spec from `configreg`,
  since it may not reach the Claude engine directly.
  It now imports `beamsetting` and `yamlengine`, and its import allowlist says so.
- A held rename marks the walk skipped instead of waiting for the next build.
  The next walk's hub-wide step then sees the value and adds its letter, so the walk converges.
- The rename line reuses the existing retired-value wording, for example
  `only-account beam.account: 2 is retired; it now reads B, which keeps what it meant`.
- `PATTERN-config-layers`' background now says that the value-rename step covers account values and their letter list.

## Tests

- `dobbyengine`: `TestRenameWorktreeValues` gains rows for a number and `default`, a number written as text,
  a number held by a list that lacks its letter, and a number above 26 left alone.
  `TestRenameEntryAccount` covers the entry field's forms.
- `hubreconcile` (tier 1): `TestEnsure_RenamesLegacyAccountValuesToListedLetters` walks a hub listing only `A` twice.
  The first walk cannot reach the board's remote: it renames `default` but holds each number, and leaves the stamp absent.
  The second walk adds `B` and `C` in a board commit that is already at `HEAD` when the prime commits its rename to `C`.
  It renames both entries, one of which has no `run_settings`, and both worktrees' files,
  and leaves the machine file byte for byte as it was.

## Merge danger

**Door:** one-way
**Blast radius:** reconcile
