# Fix a lost verdict, a lost triage line, and two message faults

Four small faults in the autonomy fold, the intake step, machine override validation and one arbiter prompt.

- **Autonomy cell fold.**
  When old `beam.autonomy_cells` rows folded into `note-to-task`,
  a row whose name sorts before `note-to-task` could lose its stricter verdict to the file's own `note-to-task` entry.
  The stricter verdict now wins in either order.
  An unrecognised verdict on the file's own `note-to-task` entry wins over a folded one, so it stays as the file wrote it.
  A folded row with an unrecognised verdict is still removed.
  A file the old fold already rewrote is not repaired.
- **Triage line after an intake.**
  If reading the autonomy level failed in the same pass that concluded an intake, the triage line was never owed.
  It is now owed for every concluded intake, and the level error is still returned.
- **Moved keys in a machine override.**
  An old key name was refused as not in the template, with the advice to remove it.
  It is now refused as moved, naming the new path.
  Because no reconcile touches a machine file, the refusal gives an unset of the old name and then a set of the new path:
  in the machine layer when the new path is a machine key, and in the hub's default layer otherwise.
  `docs/shared-libs/configengine.md` describes this.
- **Arbiter prompt.** Adds the missing space between two sentences of one recipe description.

## Merge danger

**Door:** one-way
**Blast radius:** config
