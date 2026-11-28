# stopclass: add the settlement table that decides who settles a stop

Adds the leaf package `internal/stopclass`: the stop classes a run can reach and one table that says who settles each.
Having the table in one place lets every reader of a stop's verdict get the same answer.
It imports only the standard library and does no I/O.

Nothing imports the package yet, so no run behaves differently.
`PATTERN-leaf-packages` gains its entry, including the rule that no other package decides who settles a stop class.

`Settle(class, level, haltsAtRow, lymSettles)` returns `Decision{Verdict, Bound}`.
The verdict is read in this order:

1. `operator`, when the level is `true` or `unattended` and the class's operator case holds:
   always, or from the third halt at the row.
2. `lym`, while `lymSettles` is within the class's bound.
3. `orch` otherwise.

At level `false` the verdict is never `operator`, while lym's bound still applies.

## Design decisions

- `Level` holds the same strings as `beam.autonomy`, so a consumer converts with `stopclass.Level(value)`
  and the package needs no import of `internal/dobbyengine`.
- A bound of one is one lym settle of the class at the row.
  `BoundUnlimited` marks the waits lym always settles: a pause, and a driver that has not parked.
- A bound of zero means the table grants lym no settle.
  This covers classes with no lym settle, and classes another settler handles first, such as the review arbiter or the stop tackler.
  For those, `Settle` answers for the stop that settler handed on.
- `Settle` answers only the operator cases that the class and the halt count decide.
  A driver that stays dead after a follow-up reminder (nothing sends one yet), a scope change or cancel under `true`,
  and a run that cannot finish within its agreed scope under `unattended` rest on other facts.
  `ClassDeadDriver` and `ClassRunQuestion` therefore always answer `orch`, and a caller has to detect those cases itself.
- `Settle` panics on a class or level outside the declared constants, treating it as a caller bug.
  A consumer must pass only a validated level.

## Tests

- Each class's verdicts and bound are pinned at every level, `false` included, at halt counts one, two and three.
  No class reaches `operator` at `false`.
- The reading order (operator, then lym, then orch) and the level and verdict strings are pinned.
- A leaf enforcement test holds the package's production code to standard-library imports.

## Merge danger

**Door:** two-way
**Blast radius:** stopclass
