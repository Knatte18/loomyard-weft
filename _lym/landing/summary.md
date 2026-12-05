# Rename severe halt to knock-off; at full the orch acts, then reports

A stop that waits for the operator now has one name at every autonomy level: a knock-off.
It replaces "severe halt" in code, the orch role files, the glossary and the docs.
The closed classes in `role-autonomy.md` stay as they are, now as the classes that make a knock-off.

## What changes

- **The Slack and relay line** opens `[operator] knock-off <slug> <key>:` in place of `[operator] severe halt`.
  Its producer and every reader change together:
  the dobby's posts and reminders (`internal/dobbyengine`),
  the relay's operator mention (`slackengine.KnockOffPrefix`, `KnockOffPhrase`),
  creel's slug reader for Slack-post events (`internal/creelengine`),
  and the digest's operator waits (`internal/reportengine`).
- **Identifiers.** `dobbyengine.SevereDeps`, `SevereState` and `SeverePost` become `KnockOffDeps`, `KnockOffState` and `KnockOffPost`,
  and the `Deps.Severe` field becomes `Deps.KnockOff`.
  `severe.go` and `severemention.go` become `knockoff.go` and `knockoffmention.go`.
  `hubevents.KindSeverePost` becomes `KindKnockOff` (`knock-off`), and `stopclass.ActionSeverePost` becomes `ActionKnockOff`.
- **Persisted names still read.**
  The dobby's per-run state key `severe` is now `knock_off`.
  `ReadState` and `UpdateState` move a memory found under `severe` into `KnockOff` when that holds nothing, and drop the old key on the next write.
  A hub event line whose kind is `severe-post` decodes with kind `knock-off`; the line itself stays as written.
- **The orch acts at full.**
  `role-autonomy.md` now says that at `full` an `orch` cell, and a board call no row names, is taken without asking the operator and reported afterwards, never proposed.
  The `profile-or-project` row of the settlement table now also covers taking an entry out of a project.
  It still counts only when the profile's block or the project's chain sets autonomy or a triage key.
  `docs/overview.md` carries the same table and sentence.

## Design decisions

- The legacy state key is declared as `RunState.LegacyKnockOff` and emptied on read, not left to the record's unknown-key keeping.
  An undeclared `severe` key would be carried forward under every rewrite and never read again.
- Old Slack-post event texts that open `[operator] severe halt` are not read as operator waits by the digest.
  Their text is free-form, and such a wait drops out of the digest window within a day.
- "Most severe first" in the retro stencil, the retro CLI and the overview's retro line orders proposals by severity.
  It names no stop, so it stays.
- Research reports under `docs/research/` record past studies and keep their wording.

## Tests

- `TestState_RoundTripKeepsUnknownKeys` gains a case: a record with a run's memory under `severe` reads as `KnockOff`, and a rewrite holds `knock_off` and no `severe` key.
- `TestEventJSONKeepsUnknownKeys` also decodes a `severe-post` line and expects kind `knock-off`.
- The tests that pinned the old line, phrase and names now pin the new ones.

## Merge danger

**Door:** one-way
**Blast radius:** dobby
