---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
---

## Changes

- F1: `Runner.Open` creates the session directory before `launchWithTenter` and removes it when that call fails.
  `lymtemp.SessionDir` refuses an owner that does not exist; its doc, `PATTERN-lym-files.md` and the `ForAgent` doc say so.
  `TestSessionDir` makes its gone owner with `t.TempDir()` and removes it before the sweep, and has a row for a missing owner.
  The owners other tests pass (`root`, `worktree`) are `t.TempDir()` paths; the gate passes for `lymtemp`, `tenting` and `shuttleengine`.
- F2: `PATTERN-lym-files.md` and `internal/lymtemp/doc.go` now say the sweep touches no file but a session directory's owner file.
- F3: `_lym/landing/summary.md` reads `**Door:** one-way` and `**Blast radius:** tenting`; `lym loom validate-description` accepts it.
- F4: `Root.Sweep` keeps the run directories it judged dead, and `sessionOwnerGone` counts one as a gone owner.
  `TestSessionDir_OwnedByADeadRunDirectory` asserts a dry run and an applied sweep list the run directory and its session directory.
- F5: `writeSessionOwner` reads an existing owner file and errors, naming both owners, when it differs; `TestSessionDir` has the row.
- F6: `Root.Sweep` removes an `s`-prefixed regular file whose name, cut at `.owner`, names no sibling directory (`orphanOwnerFile`).
  `TestSessionDir` covers an orphaned owner file and a crash's temporary one.
- F7: the `runPrefix` and `newRun` comments, `internal/cleanupcli/doc.go` and `docs/overview.md` describe the sweep as taking session directories too.

Red-checks, each run through `lym gate test ./internal/lymtemp -- -run TestSessionDir` with the code broken, then restored (`git diff` showed no break left):

- `TestSessionDir` failed with the missing-owner check disabled (a missing owner was accepted), with the collision check disabled
  (a differing owner file was accepted) and with the orphan check disabled (the orphan files stayed in the dry-run and applied sweeps).
- `TestSessionDir_OwnedByADeadRunDirectory` failed with the dead-run-owner check disabled (the dry run listed only the run directory).

## Self-check

- fix-code-correctness, LOW: an empty session directory stays when `launchWithTenter` fails; fixed with `os.RemoveAll(sessionDir)` on that path.
- fix-proposal, LOW: the same leak, merged with the one above; fixed the same way.
- fix-code-consistency, LOW: the `newRun` doc still named only run directories; fixed.
- fix-code-consistency, LOW: the `ForAgent` doc omitted the two new refusals; fixed.
- fix-code-consistency, unchecked set: test owners of F1; the gate passes for the three packages, and the owners are `t.TempDir()` paths, so nothing to change.

## Disputed

None.

## Deferred

None.

## Rulings

None.
