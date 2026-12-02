---
dispositions:
  - id: F1
    disposition: fixed
---

## Changes

- F1, commit `3396a6a99`: `internal/preflight/preflight.go` adds `shedrun.KeptDirRel()` to `runStateExemptRels` and one doc-comment line naming the kept directory beside the usage directory.
  `fabricengine.Clean` takes the list as anchor-relative pathspecs, and no test pinned the list's exact members, so none needed extending.
  `TestCheckResolved_LymOwnStateIsExempt` in `internal/preflight/preflight_integration_test.go` now also writes a kept landing report with `shedrun.KeepLandingReport`.
- Red-check: with the `KeptDirRel()` line removed, `TestCheckResolved_LymOwnStateIsExempt` failed in both anchor subtests under `lym gate test --tier 1`, as the kept file made the check report the worktree dirty.
  The line was restored, `git diff` showed only the intended change, and the test passed again before the commit.

- Gate repair: four comments that wrapped mid-sentence were rewritten one sentence per line, with no wording of behaviour changed.
  They sit at `internal/fabricengine/parenttips.go` (`FindLanding` doc), `internal/fabricengine/parenttips_integration_test.go` (`TestFindLanding` doc) and `internal/preflight/preflight_integration_test.go` (`TestCheckResolved_LymOwnStateIsExempt` doc).

## Self-check

- fix-code-correctness: no findings.
- fix-consistency: no findings.
- fix-proposal: no findings; a wording remark that the doc line omits the index row was judged not a finding by the fork, and no change was made.
- fix-affected-set: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
