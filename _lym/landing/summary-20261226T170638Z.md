# Send each farm run in the language of its tier

A hub can hold tiers of several languages, but every farm run went in the language `gate.scoper` names.
A Python tier in a Go hub got no wheels, and its toolchain reached the farm only through `gate.farm.toolchains`.
One unreadable toolchain or one kept-off row also held back the whole hub.
A farm run now goes in the language of its own tier, and no entry in `gate.farm.toolchains` is needed for it.
This is task 8 of the list in `docs/research/hub-several-languages.md`.

## What changes

- **Toolchains and packages.**
  The farm is offered the toolchain and system packages of every farm language the hub's tiers name (`Config.FarmLanguages`).
  `gate.farm.toolchains` is still there for a language that no tier names.
- **Dependencies.**
  A run sends its tier's language's dependencies as its own, and those of the hub's other languages beside them.
- **Unreadable toolchain.**
  It keeps only the tiers of its own language on the hub's machine.
  The listener drains when any of the provisioned toolchains resolves to another version in the anchor worktree.
- **Kept-off rows.**
  `lym peer keep-off` is judged by the row of the run's tier, on the calling machine and on the farm.
  The hub's tiers of other rows run as before.
  `lym peer list` has one line per kept-off row whose runs stay on this machine.

## Design decisions

- The code that chooses between languages reads the language table and names none of them,
  so a new row works beside the others with no edit here.
- When the dependencies of a language that only another tier names would take the lease request over the farm's frame cap,
  they are left out with a warning, so they cannot keep the run off the farm.
  Those of a language listed in `gate.farm.toolchains` still count against the cap, as before.
- Earlier builds keep working, with no new protocol version.
  The pairing's `other_rows`, the lease request's `row` and the queue report's `row_refusals` are optional fields.
  A new farm judges an earlier caller by the hub's own row, and an earlier farm judges a new caller the same way.
  So a mixed pair decides on kept-off rows for the whole hub until both sides are updated.
- A farm's refusal of one row counts as lasting, so a run does not wait for it to clear.

## Tests

There is no new top-level test function.
`TestKindRegistries_CoverEveryDeclaredKind` in `internal/gatecli` now also checks farm runs:
it takes every row of the shipped table as the hub's own, beside a tier of every other row,
and breaks and keeps off each row in turn.
`TestConfig_LanguageRowReads` in `internal/gateslot` checks the offered languages and packages over the same rows.
Existing table tests in `internal/gatecli`, `internal/peercli`, `lymnet/farmserve` and `lymnet/farmlisten` have new rows.

## To check by hand

- No run was made on a real farm.
  On a hub with a Go and a Python tier, run each on a farm and confirm that the Python run finds its CPython and wheels,
  with `gate.farm.toolchains` empty.
- No earlier build was run against this one.
  Confirm that an updated caller gets a run on a farm of an earlier build, and the reverse.

## Merge danger

**Door:** two-way
**Blast radius:** farm
