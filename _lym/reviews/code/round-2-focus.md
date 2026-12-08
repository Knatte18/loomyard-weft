---
round: 2
focus:
  - "Check whether any copy of the change description into `_lym/kept/description.md` is left: `internal/landingshed/landingrecord.go` (`keepDescription`), `internal/landingshed/finalize.go#recordLanding` and its early-return condition, `internal/shedrun/kept.go`, `internal/lymdirs/dirs.go`, `internal/landingshed/deps.go`, and `TestFinalize_RecordsWhetherTheLandedDiffIsEmpty`. If a copy remains, check that `pattern/PATTERN-run-records.md`'s kept-records list and `internal/loomcli/landingindexrow.go#keptRecordPaths` name it."
  - "Check that the empty-landing notice line built in `internal/dobbyengine/passes.go` (`landNoticeLine`) and fed from `internal/battencli/dobbyreads.go` names the change description the darn writer commits at `_lym/landing/summary.md` and a verb that reaches it once the worktree is gone (`lym report landed --slug <slug> --extract <dir>`), and that the `TestLandNotices` rows expect that line; check that the new imports in battencli form no import cycle."
  - "Check every `Root-Cause:` trailer in the range names the real defect (an empty landing went unreported unless `beam.land_notice` read on, and nothing told the orch where the committed description lives), not a deleted report."
  - "Check that `contracts/orchrole/orch-role.md` under `## After landing` tells the orch an empty landing's line comes whatever `beam.land_notice` reads and what to do with it, without contradicting the sentence that a successful landing is reported only by the landing notice."
  - "Check that `_lym/landing/summary.md` makes no claim the diff does not bear out, in particular that the description stayed only in the records worktree, and that its Design decisions bullet on `darn.report_dir` does not imply that passage reaches a docs-profile run, whose darn row in `internal/runprofile/template.yaml` sets no `report_dir`."
---

The focus items follow the open sites of round 1: the kept-copy design, the notice's pointer and trailer, the orch role, and the change description.
