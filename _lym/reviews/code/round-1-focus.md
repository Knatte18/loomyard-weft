---
round: 1
focus:
  - "Assertion inventory for the folds and the deleted `internal/battencli/recordleak_integration_test.go`: map each check the removed steps and subtests made to where it is made now, under the same preconditions, and settle whether any was dropped or weakened beyond the one the `Loosened-Check:` trailer declares."
  - "`stepSeedChild_SeedsTheChildFromItsOwnEntryOverPrimesBattenRecords`: the real status read (and its status-lock directory check) now follows Seed-Child and a `shedrun.WriteSeed` on the child, and the run setting and prime's committed records share one create. Settle whether each assertion can still fail for the defect its original step guarded against."
  - "The same `SeedChild` group and its `sharedHub` setup: settle whether prime's committed batten records and the other state the merged step leaves affect what the later steps on that hub check."
  - "`TestWorktreeCreate_ForksFromTheBeam`: settle whether the prime is in fact dirty when the armed member is created, whether the reordered subtests depend on each other's pairs or on the prime being restored to clean (including under a `-run` filter on one subtest), and whether the comments state those dependencies truthfully."
  - "`TaskOfAGroupingProjectForksFromThePrime`: check against the production create path that reading `beamForkParent` still covers what the subtest name and function comment claim, and that the premise that other create tests assert or exercise a prime-forked pair holds."
  - "The claim that no row after Seed-Child reads the recipe (FourRowRun comment and commit body): check it against the production rows, Run-Shed, Land and Worktree-Teardown included, and whether dropping the tapestry run of the whole list loses coverage."
  - "The census text in `docs/research/test-git-call-sources.md` and `docs/research/README.md`: check the figures, their units (code git processes against all git processes), the tree and before-run they are compared against per the record's parent decision, the attribution of the fall, the statement of what stays open, and whether the two copies agree with each other and with the commit messages."
  - "Stale references after the rename and deletion: search comments, docs and test lists for the removed step, subtest and file names, and check that the rewritten file header and function comments in the changed test files match the code and the comment convention."
---

Seed focus for round 1. The diff is two commits: a test fold in `internal/battencli` and a census record under `docs/research/`. The record carries no plan, so the per-card check does not apply.
