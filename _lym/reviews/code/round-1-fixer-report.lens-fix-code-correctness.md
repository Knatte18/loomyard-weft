```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the code correctness of the fixer's test restructuring in `dobbydeps_integration_test.go` and `dobbynoticestamp_integration_test.go`, with `go vet` clean and the gate passing.

**Findings**

1. MEDIUM — `_lym/landing/summary.md`, the "Eight tests that each built a hub now share two rigs" bullet.
   - The bullet says six landing tests became subtests over one rig.
   - Only five did: `LandsOnlyAFlaggedBeam`, `MarkReadyCommitsAnUncommittedFlaggedRecord`, `FileTaskReleasesTheTaskAndCodeReviewCapsReadTheHubConfig`, `PullRequestRecordedReadsTheBeamLandingRecord` and `LandNoticeReadsTheRunsWorktreeLayer`.
   - The sixth, `TestHubDobbyDeps_RunSettingsReadTheBoardOncePerTick`, kept its own rig, which the same bullet says.
   - The count should be five landing tests, seven in all, not "Six" and "Eight".

2. LOW — the doc comment of `TestHubDobbyDeps_LandingSeamsOverOneRig`.
   - It says the later subtests "need the rig's board as the rig seeds it".
   - The third subtest files `b-merge-in` into the board and writes anchor `loom.yaml` and `motif.yaml`.
   - The real ordering constraints are narrower: the first subtest needs an unflagged beam, and the landing-record and land-notice subtests need no landing record and no worktree-layer setting yet.

**Checked, no defect found**

- **Variable scoping:** the subtests declare `err`, `deps` and `path` with `:=` in their own closure scopes, and the third subtest's `deps := hubLandDeps(...)` shadows the outer `deps` only inside its own closure. The package vets and builds, and the gate passed (349 passed, 0 failed).
- **State order:** I traced what each subtest writes against the next one's starting assumptions.
  - `Land` writes only the request file under `.lym/beam/`, so it does not dirty the landing directory the ready-record `git status` check reads.
  - Nothing before the `PullRequestRecorded` subtest writes a landing record, since `land` never calls `UpdateLanding`.
  - The `FileTask` subtest writes the anchor config and the board, not the beam's `beam.yaml`, so the land-notice defaults still read false and `stops`.
- **Orch-mail subtests:**
  - `postedBefore` is taken at the start of the second subtest, so the `[postedBefore:]` slice cannot go out of range.
  - The second subtest builds new deps, so its refusal episode is fresh.
  - The first subtest's journal count of "the run halted" lines holds only while it runs before the second, which the parent's doc comment states.
- **Red-check:** the fixer's two breaks (the not-ready check in `land.go` and `stamp` in `dobbydeps.go`) failed the first landing subtest and both orch-mail subtests. Only these three subtests were red-checked; the other three landing subtests moved with their assertions unchanged, and the rubric says a merge of narrow tests is no finding unless it leaves a case uncaught.

**Tool calls:** none; my context already held every changed file and the gate output.
