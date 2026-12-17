---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
---

# Code review round 2 — fixer report

## Changes

- F1 (`c12c69520`): `shellguard.StrayLymDirs` gains `DirNames`, filled by `withStrayLymDirs` in `internal/shuttleengine/config.go`.
  `shellguard` no longer imports `internal/lymdirs`, and its import allowlist and `doc.go` sentence are back to their earlier set.
- F2 (`_lym/landing/summary.md`, not committed by this round): the Landing check section says the halt is decided from the two trees and names the `PathsAt` seam, and the Tests section names both landing rows.
  The `StrayLymDirs{…}` and directory-names sentences were updated for F1.
  `lym loom validate-description` passed.
- Self-check (`a23acff81`): `TestNewRunner_RefusesUnusableToldPaths` asserts the directory names of each accepted pair.
  Red-checked at tier 0 with `.lym` removed from `withStrayLymDirs`: the `subpath_anchored` row failed with `DirNames = ["_lym"]; want ["_lym" ".lym"]`.

Gates passed: `lym gate test --guards` on `shellguard` and `shuttleengine` before `c12c69520`, and on `shuttleengine` before `a23acff81`.
`lym gate test --tier 1 ./internal/shellguard` passed (625 of 625).
After the first gate, only one comment line in `straylymdirs.go` changed before its commit, to satisfy `lym loom lint-comments`.

## Self-check

- fix-code-correctness, LOW: no test pins the `DirNames` the runner supplies. Fixed as proposed (`a23acff81`).
- fix-proposal, LOW: the same gap. Fixed with the above.
- fix-code-consistency: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
