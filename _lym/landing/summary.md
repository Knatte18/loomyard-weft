# Fix a lost verdict, a lost triage line and a moved-key refusal

Four small, independent faults are fixed.

- **Folding old autonomy cells.**
  When `beam.autonomy_cells` held both a retired note row and a `note-to-task` entry at the same level, the strictest verdict should win.
  A retired row whose name sorts before `note-to-task`, such as `darn-from-note`, lost its verdict to the file's own entry, so an `operator` could become an `orch`.
  The stricter of the two now wins whatever the order of the names.
- **Triage line after an intake conclusion.**
  When the prime's `beam.autonomy` could not be read in the same pass that concluded an intake agent, the triage line was never owed, and the cleared intake record left nothing to retry from.
  The line is now owed whenever an intake was concluded, and the level error is still returned.
- **Moved keys in a machine override.**
  `ValidateMachine` refused an old key name as missing from the template and advised removing it.
  It now refuses the key as moved and names its new path.
- **Arbiter prompt.**
  The description of a run that files board entries joined two sentences without a space.

## Design decisions

- No reconcile touches a machine override, so the refusal of a moved key there does not name one, unlike the refusal for a local override.
  It names the `--unset` of the old key in the machine layer, then a `--set` of the new one:
  in the machine layer when the new path is a machine key, and in the hub's default layer otherwise.
- In the fold, an empty verdict yields to the other one whichever side it stands on,
  and an existing `note-to-task` entry with an unknown verdict stays as written, as before.

The first three fixes each have a case in an existing test; no new top-level test was added.

## Merge danger

**Door:** two-way
**Blast radius:** config
