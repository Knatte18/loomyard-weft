---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The floor check is made as proposed, with two changes. The proposed call would have printed \"still fails lym's floor after the install\" on a farm that installed nothing, so toolBelowFloor now takes the failure clause from its caller. The proposal's \"no forgetToolLines call is needed there\" holds only for the first Provision: a running server keeps the cached lines, so an upgrade made by hand was never seen, and the branch now reads them again before the check."
---

# Fixer report, round 1

## Changes

### F1, commit 77d545f5d

- `internal/farmserve/provision.go`: a machine with no package tool now refuses the Provision when git or tmux fails lym's floor.
  `toolBelowFloor` takes the clause that follows the tool's name.
  The install path's text is unchanged, and the new branch says "fails lym's floor, and the farm has no package tool".
- `internal/farmserve/serve.go` (`Options.AptGet`), `internal/farmserve/doc.go` and the `provision` doc comment state the refusal.
- `_lym/landing/summary.md` states it too. `lym loom validate-description` passed.
- `internal/farmserve/apt_integration_linux_test.go`: `TestProvisionInstallsTheLanguagesPackagesAndRefusesAToolStillBelowTheFloor`
  gains the row `AGitBelowTheFloorWithNoPackageTool`.
  Red-checked with the branch's `toolBelowFloor` call removed: that row failed with `provision() cause = ""`, and the other rows passed.
  The code was restored and `git diff` was empty.

### F1 self-check follow-up, commit e1df302cd

- `internal/farmserve/provision.go`: the no-package-tool branch calls `forgetToolLines` before the floor check.
  The `toolBelowFloor` doc comment now describes its `failure` argument correctly.
  No test was added for the re-read.

The last tier 1 run of `./internal/farmserve` passed 247 of 247, and the comment lint passed.

## Self-check

- fix-code-correctness, LOW (the no-package-tool refusal reads cached tool lines, so it outlasts an upgrade): fixed.
- fix-proposal, MEDIUM (the same defect): fixed, merged with the line above.
- fix-consistency, LOW (the `toolBelowFloor` doc comment misdescribes `failure`): fixed.
- fix-affected-set: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
