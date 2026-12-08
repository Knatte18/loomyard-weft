# Drift judge guard blocks a run on lym's own config reconcile after an upgrade

`drift-guard-config-reconcile` · Note · bug, drift, reconcile, config

Imported from [issue #418](https://github.com/Knatte18/loomyard/issues/418).

## What was seen

A darn run was at Drift-Recheck with its drift judge session open when the machine rebooted for an OS upgrade.
After the reboot, the new lym build's config reconcile rewrote the run's records-side `_lym/config/beam.yaml`
(`beam.autonomy: true` to `halts`) and committed it on the records branch.

Drift-Recheck then blocked with a decision halt:
"the judge session changed what it may not: records: src/csharp/NORCE.Models/_lym/config/beam.yaml was changed".
The judge did not change the file; lym's own reconcile did.

## Tried

- `lym loom goto --to Drift-Recheck` and `lym loom resume`: the resume re-checks against the old snapshot and blocks again.
  The judge window's start stays at the first session's open time, so the goto starts no fresh judge.
- Restoring the file's content to the snapshot HEAD's blob, with and without an mtime before the window: still flagged.
- `lym drift amend <slug> --restore`: refused, since the records match their commit.

The only way forward the halt names is resetting the records branch to the snapshot HEAD,
which would drop the run's own later loom commits as well as the reconcile commit.

## Expected

- The judge guard ignores changes made by lym's own config reconcile, or the reconcile skips a worktree whose judge session is open.
- A goto onto Drift-Recheck takes a fresh snapshot and opens a fresh judge window.
- The reconcile and the dobby agree on the retired value: the dobby refuses `beam.autonomy: true` while the guard demands it back.