# Drift judge guard blames the judge for config changes it did not make

`drift-judge-guard-attribution` · Task · bug, drift, reconcile, config · running · Code-Burler-Review

Bundles issues [#419](https://github.com/Knatte18/loomyard/issues/419) and [#418](https://github.com/Knatte18/loomyard/issues/418).
Both are the drift judge guard at `Drift-Recheck` blaming the judge for config changes it did not make, with no exit but a revert.

## Case 1 (#419): changes outside the judge's work

The guard halted a run at `Drift-Recheck` five times (anomaly `escalation-to-human`)
because a tracked file under `_lym/config/` differed from the snapshot taken before the judge session.

1. The judge session's window ran from 10:21:42Z to 15:59:05Z, about 5.5 hours, because the session sat idle waiting on a parent ask.
   Any edit to a config file in that span, by the parent, the operator or another tool,
   was attributed to "the judge session or a process working beside it".
2. Two later resumes flagged the same file with a modification time before the window opened, and still halted:
   `beam.yaml was changed (modified at 2026-12-07T09:00:00Z, before the judge session opened at 2026-12-07T10:21:42Z); restored since the last check: none`.
3. Each halt's way forward asks to restore the file from HEAD, delete the capture scratch directory and run `lym loom resume`.
   It offers no way to accept a legitimate change, and each resume re-halted with the same text.

## Case 2 (#418): lym's own config reconcile

A darn run was at Drift-Recheck with its judge session open when the machine rebooted for an OS upgrade.
The new lym build's config reconcile rewrote the run's records-side `_lym/config/beam.yaml`
(`beam.autonomy: true` to `halts`) and committed it on the records branch.
Drift-Recheck then blocked: "the judge session changed what it may not: records: .../_lym/config/beam.yaml was changed".

Tried: `lym loom goto --to Drift-Recheck` and `lym loom resume` re-check against the old snapshot and block again,
since the judge window's start stays at the first session's open time.
Restoring the file's content, with and without an older mtime, is still flagged.
`lym drift amend <slug> --restore` is refused, since the records match their commit.
The only way forward named is resetting the records branch to the snapshot HEAD, which drops the run's later loom commits too.

## Expected

- Compare content or hash against the snapshot,
  and attribute only changes made while the judge was running, never across an idle wait or before the session opened.
- The guard ignores changes made by lym's own config reconcile, or the reconcile skips a worktree whose judge session is open.
- A goto onto Drift-Recheck takes a fresh snapshot and opens a fresh judge window.
- A verb accepts the current state of a named path as the new baseline, so a legitimate change does not force a revert.
- The reconcile and the dobby agree on the retired `beam.autonomy: true`.
