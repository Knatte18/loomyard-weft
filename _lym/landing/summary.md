# Record reinterpretations silently on a hub's first config write

A fresh `fabric clone` of two repositories that held no hub config logged two warnings from the config reconcile walk.
One said a reinterpretation flagged `loom.code.auto_accept` and the unset `orch.remote_control`.
The other said that no notifier was installed, so the orch was not mailed.
The new hub had no earlier values whose meaning could have changed.

## Cause

The walk's hub-wide step seeds absent base files from the templates, then applies every reinterpretation whose board marker is absent.
On a new hub no marker exists, so every change ran its `Rewrite` on files the same walk had just seeded.
Changes that flag a value taken from the template default flagged those files, and the walk mailed the flags to the orch.

## Change

- `reconcileHubWide` checks, once the prime's config files are folded into the board's and before the reconcile seeds anything, whether the board holds a config file of any registered module (`holdsNoModuleConfig`).
- When it holds none, `applyReinterpretations` writes each change's marker and runs no `Rewrite`.
  The markers join the hub-wide commit, so later walks treat every change as applied, and no line reaches the orch or the log.
- A hub that has been reconciled before always holds hub-wide module files on its board, so it never takes this path.
  A hub whose config lives in the prime's anchor still has those values judged, since the fold lays them into the board before the check.

## Design decisions

- The test for a first write reads the board after the fold, not the prime's files or the markers alone.
  A board with no marker but with config files is an older hub that predates the reinterpretations, and it must still be judged.
- A first write writes markers only rather than running `Rewrite` and dropping its lines.
  A change that reads beyond its base file, such as the beam ones that read the worktrees, then writes nothing on a hub with nothing to carry.

## Tests

`TestEnsure_FirstConfigWriteMarksEveryReinterpretationAndMailsNothing` removes a forged hub's whole board config directory, which leaves the state a new clone's board is in, and walks it.
It asserts that the orch gets no mail and that the board tracks the marker of every registered reinterpretation.
On the code before this change the walk mails the loom and orch flags, so the test fails there.
The pattern background for config reinterpretation and the package doc state the first-write rule.

## Merge danger

**Door:** one-way
**Blast radius:** hubreconcile
