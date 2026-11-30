# Rename the `unattended` autonomy level to `full`

`beam.autonomy` now takes `false`, `true` or `full`.
`full` is the level formerly called `unattended`, and its rules are unchanged.
The operator calls the setting "auto" and finds "full" the clearer name for its highest level.

The new name runs through the config value, the Go identifiers, the stencils, the orch role texts, the docs and the glossary.
The glossary's autonomy lines now allow "auto", "full auto" and "auto full", and list "unattended mode" among the words not to use.
Uses of "unattended" that mean only "no one is watching" stay.

## Design decisions

- **`unattended` is refused, not aliased.**
  Every path that checks `beam.autonomy` rejects it like any other unknown value.
- **Existing values are migrated.**
  Reconcile rewrites the hub's `beam.yaml` and the beam settings in the hub's run profiles once per hub.
  It renames the value in board entries' `run_settings` on every walk.
- **Local files are migrated once per machine.**
  They are untracked, so the hub-wide marker cannot guard them.
  A second marker lets each machine rewrite the local `beam.yaml` of every worktree but the prime, where that file decides the value.
  The prime's local file and a worktree's own `beam.yaml` are only flagged, with the command that fixes each, in the notice to the orch.
- **The per-machine marker is written even when a rewrite fails.**
  A failed file is flagged in that notice and not retried.
- **Old halt notices still settle.**
  The orch role treats a notice stamped `autonomy: unattended` as `full`.
- **Refusals name the right layer.**
  When a worktree's local file holds a refused per-task beam value, the way forward now says `lym config beam --layer local`.
  This applies to every per-task beam key that is checked, not only `autonomy`.

## To do by hand

- Upgrade every machine of the hub.
  A build from before this change does not know `full`, and refuses the beam config while a layer holds it.
- Run the commands in the reconcile notice for the files it flags.
  Until then, the beam config does not load in a worktree where `unattended` still decides the value.
- Update the hub's `nicknames` heddle entry, and any private instruction file that copies it, so "auto full" and "full auto" name the `full` level.

## Merge danger

**Door:** one-way
**Blast radius:** hub
