---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The proposed gate, holding unless this walk's hub-wide step ran, does not close the defect: a dirty board with nothing behind its upstream, or none, runs the step (internal/fabriccore/boltpull.go BoltPullRule), and an uncommitted list that already holds the letter is never committed. Numbers are held instead while the board's claude.yaml has uncommitted changes, in the worktree rename and the entry carry alike, which also lets a pair call and an offline walk rename against a committed list."
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
---

# Fixer report, code round 1

## Changes

- **F1** (commits `7ffff590c`, then `3ccf7558d`).
  The first commit applied the proposal. The self-check showed it incomplete, and the second commit replaced its gate:
  - `fabricengine`: new `Bolt.FileUncommitted`.
  - `hubreconcile`: new `accountLettersForRename` returns the list and whether its file is uncommitted;
    `reconcileWorktree` and `carryMovedRunSettings` both use it.
  - `dobbyengine`: `RenameWorktreeValues` and `RenameEntryAccount` take `holdNumbers`; `default` is still renamed.
  - Docs: the `hubreconcile` and `dobbyengine` package docs, `PATTERN-config-layers` and the change description.
  - Tests: a `holdNumbers` row in `TestRenameWorktreeValues` and in `TestRenameEntryAccount`.
    `TestEnsure_RenamesLegacyAccountValuesToListedLetters` now keeps an uncommitted list `[A, B, C]` through a walk with the remote unreachable, a pair call and a walk whose hub-wide write runs.
    `carryHub` lays its board dir out as a git checkout with no commit, since the carry now reads the board's git status.
  - Red-check: with `holdNumbers` forced false at both `walk.go` call sites, the integration test failed on the prime's `beam.yaml` after the skipped walk, the pair call and the second walk, on the entry accounts and on the stamp.
    With `holdNumbers ||` removed from `RenameEntryAccount`, the row `a_caller_holding_numbers_keeps_one_its_list_holds` of `TestRenameEntryAccount` failed.
    With it removed from `RenameWorktreeValues`, the matching row of `TestRenameWorktreeValues` failed.
- **F2** (commit `7ffff590c`).
  `boardAccounts` also returns each entry's `run_settings`, and the integration test asserts those of `with-settings`.
  Red-check: with `entry.RunSettings = nil` in `RewriteEntrySettings`, the assertion failed with `map[]`.
  The review's own suggested break, dropping the write-back, was not tried.
- **F3** (commit `7ffff590c`).
  The line about the three values closes the `LookupAutonomy` bullet again, and the account bullet follows it.
- **F4.** `**Blast radius:** accounts` in `_lym/landing/summary.md`, left uncommitted as a run record.
  `lym loom validate-description` passed after the last edit of that file.

- **Gate findings** (commit `47ff92b7a`).
  The round's gate refused wrapped comment lines in `walk.go` and `accountletters_integration_test.go`.
  Those comments, on `walkHub`, `carryMovedRunSettings` and the integration test, are rewritten as one sentence per line.
  No code changed.

Final gate, run after that repair: `lym gate test --gate code-burler-fix` passed (tier1, and the tier0 guards that key selects).

## Self-check

The forks ran on the first commit.
The second commit answers them, and neither it nor the comment repair had a fork pass.

- fix-code-correctness, BLOCKING (a hub-wide step that ran does not mean the list is committed): fixed.
- fix-code-correctness, LOW (a pair call's held number has no retry, against the doc comment): fixed-differently, since a pair call no longer holds a number whose letter the committed list holds.
- fix-proposal, BLOCKING (same defect as the first line): fixed.
- fix-proposal, LOW (same as the pair-call line): fixed-differently, as above.
- fix-consistency, LOW (same as the pair-call line): fixed-differently, as above, in place of the proposed sentence.
- fix-affected-set: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
