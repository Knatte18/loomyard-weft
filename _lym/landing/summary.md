# Name the autonomy levels off and on

`beam.autonomy` now takes `off`, once `halts`, and `on`, once `full`.
What each level does is unchanged.
The code, config, command input and output, status bar, role files, stencils, docs and glossary all use the same names:

- **auto off** is `beam.autonomy: off`, the default.
- **auto on** is `beam.autonomy: on`.
- **full auto** is auto on while the operator is away. No key stores it.

The autonomy table's columns read `auto off` and `auto on`, and its cells are named `<action>@off` and `<action>@on`.

## Stored config

Every reader still takes `halts` as `off` and `full` as `on`, so a hub that is not reconciled yet runs at the level it had.
The config reconcile rewrites the earlier names in the hub's `beam.yaml` and run profiles,
in each worktree's tracked and local `beam.yaml`, and in the `run_settings` of the board's entries.
Notice stamps, triage records and clicks from a status bar not yet redrawn are read the same way.

The YAML reader in use takes a bare `on` or `off` as text, and table rows in `config_test.go` pin the bare and the quoted form.
The template and the rewritten files quote the value, for readers that take the bare word as a boolean.

## Telling old and new `@off` cells apart

An earlier version had another level `off`, whose cells were dropped, and a file may still hold one.
A tracked marker, `_lym/config/reinterpreted-beam-autonomy-off-on`, stands beside each `beam.yaml` that uses the current names:

- Without the marker, `@off` is of the earlier level.
  It is ignored, and the reconcile removes it. `@halts` and `@full` read as `@off` and `@on`.
- With the marker, `@off` is the current level's cell.

The reconcile carries a file's cells and writes its marker in one commit, the hub's file first and then each worktree's.
The prime worktree gets no marker, since its config is the hub's file.
`lym config beam --set` or `--unset` of a cell first reconciles a file that has no marker, and refuses when it cannot.
An `@off` cell typed by hand, or in the editor, into a file without the marker counts as an old one and is removed.

## Other design decisions

- The notice for the earlier move to two levels now only reports.
  The new reinterpretation does the rewriting and the folding of retired cells, so one step owns both.
- That notice runs before the one that turns the old booleans into `off`,
  so it never reports a value that the same reconcile wrote.
- The reinterpretation IDs that end in `-autonomy-full` keep their names, since markers in existing hubs hold them.

## Mixed versions

An older build on another machine refuses `off` and `on` as levels, and acts as at `halts` while it cannot read one.
When it reconciles, it may rewrite `off` to `halts` in a worktree's files and remove a new `@off` cell there.
Update every machine of a hub before setting such cells.
A `halts` or `full` that an older build writes into the hub's `beam.yaml` later still reads right, but is not rewritten there.

## Not run

The changed packages build and vet clean. No test was run while writing the change.
No new test area was added: the cases are rows and assertions in existing tests, some of which were renamed.

## Merge danger

**Door:** one-way
**Blast radius:** autonomy
