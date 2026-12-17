---
dispositions:
  - id: F1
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

# Fixer report, code round 1

## Changes

- F1: `strayLymStop` now halts on a root `_lym` or `.lym` path that the task head's tree holds and the branch point's tree does not.
  `fabricengine` had no read answering this for a list of paths, so `Fabric.PathsAt` was added over `gitrepo.TreeHasPath` and wired as `Deps.PathsAt`.
  The `ChangedPaths` and `PathsAt` readers moved to `internal/loomcli/landingparentpush.go` to keep `landingdeps.go` within its length ratchet, which was lowered to the new count.
- F3: the destination alternative now accepts redirects, a comment and a quoted path with spaces; `-t` may end a flag cluster; `git mv` is matched.
  It also stops denying a move out to a quoted destination, which the old terminator refused.
- F4: `StrayLymDirs.Check` runs the row text check on the built row, and `withStrayLymDirs` leaves the row out with a warning when it fails.
  No test was added: the case never broke in a run, and the landing halt still catches a committed path when the row is left out.
- F5, F6: `docs/overview.md` names the landing halt and the conditional row.
- F7: the directory names are compared with `==`, and the shell row's false denies are named in its doc comment.

### Red checks

- `TestFinalize_LymDirsOutsideTheAnchor` (tier 0), with the branch-point filter inverted: `SummaryAtTheRootHalts` and `CacheFileAtTheRootHalts` got `done`, and `ModifiedPathTheBranchPointHoldsLands` got `stuck`.
- `TestRows_PatternsDenyAndAllow` (tier 1), with the old destination, `-t` and `git mv` handling: the new deny rows for F3 passed through and both move-out rows were denied.
  One row that stayed green under that break was dropped.
- `TestRows_PatternsDenyAndAllow` (tier 1), with the pre-self-check destination restored: the three rows added after the self-check failed.
- The `PathsAt` entries in the seam lists of `internal/loomcli/wiring_seams_test.go`, `internal/battencli/wire_seams_test.go` and `internal/testkit/envkit/envkit.go` were not red-checked.

## Self-check

- fix-code-correctness, MEDIUM, a destination before the closing quote of a double-quoted `-c` script passed: fixed.
- fix-code-consistency, BLOCKING, `PathsAt` missing from the `envkit` env and the `battencli` seam list: fixed.
- fix-code-consistency, MEDIUM, `internal/landingshed/doc.go` described the worktree-based check: fixed.
- fix-proposal, MEDIUM, a move out of a single-quoted source was denied: fixed.
- fix-proposal, LOW, a case variant of `_lym` lands on a filesystem that ignores case: fixed differently.
  The doc comment of `strayLymStop` names the gap; restoring case folding would undo F7.
- fix-proposal, LOW, `_lym2>log` was denied: fixed.
- fix-proposal, outside its lens, no severity given, a copy out with `-t` is denied: fixed differently.
  It predates this round, and the pattern's doc comment now names it.

## Disputed

None.

## Deferred

None.

## Rulings

None.
