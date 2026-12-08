# Drift judge guard blames the judge for changes outside its work and offers no way to accept them

`drift-judge-guard-misattributes` · Note · bug, drift

Imported from [issue #419](https://github.com/Knatte18/loomyard/issues/419).

The drift judge guard halted a run at `Drift-Recheck` five times (anomaly `escalation-to-human`) because a tracked file under `_lym/config/` differed from the snapshot taken before the judge session.
Two parts of the guard's report are wrong or unhelpful.

## What happened

1. The judge session's window ran from 10:21:42Z to 15:59:05Z, about 5.5 hours, because the session sat idle waiting on a parent ask.
   Any edit to a config file in that span, by the parent, the operator or another tool, is attributed to "the judge session or a process working beside it".
   The first halt quoted: `beam.yaml was changed (modified at 2026-12-07T15:57:52Z, inside the judge session's window from 2026-12-07T10:21:42Z to 2026-12-07T15:59:05Z, so by the judge session or a process working beside it)`.
2. Two later resumes flagged the same file with a modification time before the window opened, and still halted:
   `beam.yaml was changed (modified at 2026-12-07T09:00:00Z, before the judge session opened at 2026-12-07T10:21:42Z); restored since the last check: none`.
   A change that predates the session cannot have been made by the judge, yet the guard treats it as the judge's change and demands a restore.
3. Each halt's way forward asks the parent or operator to restore the file from HEAD, delete the capture scratch directory and run `lym loom resume`.
   It offers no way to accept a change that is legitimate or that predates the session, and each resume re-halted with the same text (four consecutive resumes, `loom-halt-3` to `loom-halt-6`).

## Why it is abnormal

A guard meant to catch writes by the judge session fires on writes that are provably not the judge's, and its only exit is to revert someone else's work.
The long idle window makes the attribution unreliable whenever a judge waits on a parent.

## What to do

- Compare the file's content or hash against the snapshot, and attribute only changes whose modification time falls while the judge was running, not across an idle wait.
- Never report a change whose modification time precedes the session window as made by the judge.
- Offer a verb to accept the current state of a named path as the new baseline, so a legitimate change does not force a revert.

Provenance: task `scenario-fixture-missing-fails`; notes `loom-halt-2.md`, `loom-halt-3.md`, `loom-halt-4.md`, `loom-halt-5.md`, `loom-halt-6.md`.
