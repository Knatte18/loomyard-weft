# Add internal/stopclass: the table of who settles each stop class

A new leaf package, `internal/stopclass`, holds the stop classes as named constants and one settlement table.
`stopclass.Settle(class, level, haltsAtRow, lymSettles)` returns a `Decision{Verdict, Bound}`:
the verdict is `lym`, `orch` or `operator`, and the bound is how many settles of the class at the row the table grants lym.
It reads each row in a fixed order:

1. `operator` when the level is `true` or `unattended` and the class's operator case holds, always or from the third halt at the row.
2. `lym` while `lymSettles` is within the class's bound.
3. `orch` otherwise.

At level `false` the operator case never applies, so no class reaches `operator` there.

The package exports `Class`, with one constant per row, `Level` (`LevelOff`, `LevelOn`, `LevelUnattended`) and `Verdict`.
The `Level` values are the strings `beam.autonomy` holds, so a consumer converts a level read from config with `stopclass.Level(value)`.
The package imports only the standard library and does no I/O.
`pattern/PATTERN-leaf-packages.md` gains its entry, and `TestLeafInvariant_StandardLibraryOnly` enforces the import cap.
Nothing calls `Settle` yet; the driver rows and the dobby's rules that take their bound from it follow separately.

`stopclass_test.go` pins every class's verdict and bound at each level for the first, second and third halt at a row,
and checks that no class reaches `operator` at `false`.
A second table pins the read order: a third halt outranks lym's bound, and lym's bound outranks the orch.

## Design decisions

- Each bound takes one of three values.
  A bound of one covers lym's own retries: the board claim's sync and re-step, the fresh start after an agent failure, the resume past a bounce budget and the re-step after gate attempts run out.
  `BoundUnlimited` covers the two waits lym always settles, a pause and a driver that has not parked.
  Every other class has a bound of zero.
  Either the class has no lym settle, or another settler applies its own rule first: the review arbiter, the stop tackler, the hand-over to a newer build, the landing's own handling, the dobby's respawn and revive caps.
  `Settle` then answers the verdict for the stop that settler hands on.
  So `Settle` never answers `lym` for a stop the arbiter or tackler is still handling, and the caller needs no second function for a hand-on.
- `Settle` answers only the operator cases a count can show: always, or from the third halt at the row.
  The dead-driver row's operator case, still dead after the chase, and the agent-question row's cases, a scope change or cancel under `true` and a run that cannot finish under `unattended`, rest on facts no count holds.
  The orch or the dobby judges those, so `Settle` answers `orch` for both rows.
- The third-halt case holds from the third halt onwards, so a fourth halt at the row stays severe.
- `Settle` panics on a class or level outside the package's constants.
  Callers convert levels from config that the config layer already validated, so an unknown value can only come from a caller's bug.
- `Class` values are kebab-case words such as `board-claim` and `agent-failure`, so a halt can record its class with one word.

## Merge danger

**Door:** two-way
**Blast radius:** stopclass
