```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. Per change, I looked for what the change forces outside the lines it touches.

**Per change: the set I found, and whether it is covered**

- **`pullrequest.API.Merge` now returns `(string, error)`.** Every implementer and caller is updated: `Client`, `prkit.API`, `fakePullRequestAPI`, `closeRecordingAPI`, and the one production caller `finalize_pr.go:504`. Covered.
- **`runFixReview` takes an `entry` argument.** The only caller is `finalize.go:1527`. Covered.
- **New `Deps` fields `KeptDir`, `FindLanding`, `CommitTime` and `IndexRowBase`.**
  - `landingDeps` sets all four.
  - `memberLandingDeps` goes through `landingDeps`, so it inherits them.
  - The `envkit` `nilLegal` table lists the three seams.
  - The `landingshed` import allowlist gains `shedrun`.
  - Covered.
- **`ParentReviewFiles.Kept`.** `ParentReviewFilesOf` is the only place that builds the struct. Covered.
- **New kept directory under `_lym`.**
  - Staged by `statusCommitPathspec`, `commitRunStatus` and `PathsOutsideRunRecords`, with tests.
  - `lymdirs` constants, its `doc.go`, the `shedrun` doc and `docs/overview.md` (table row, exclude-line text, report verb) are updated.
  - The exclude line is seeded through `seedWeftArtifactExcludes`, and its tests are updated.
  - Not covered: the two path lists in F1 and F2 below.
- **PATTERN changes.** `PATTERN.md` carries the declared text for both `PATTERN-run-records` and `PATTERN-pair-remote`, matching the declarations exactly. The `pattern/` background files and the `PATTERN-sole-parsers` list are updated. I saw no deletion of an `archive/` tag in the diff. Covered.
- **`lym report landed`.** `reportcli` `cli.go`, `doc.go`, the `reportengine` `doc.go`, `docs/overview.md` and the `seam_enforcement_test` allowlist are updated. I found no spec under `contracts/` that describes the report verbs other than raddle's, so nothing else is owed. Covered.
- **Commit messages.**
  - Both `Loosened-Check:` trailers name a test and a cause: more fixture builder calls, and an import the allowlist rejected.
  - I found no `Pattern-Departure:` trailers and no `Root-Cause:` trailers needed.
  - Covered.

**Findings**

**F1 — MEDIUM, scope.** `internal/preflight/preflight.go:32`
- `runStateExemptRels` lists the usage directory, run records and friction as lym state the worktree-clean check ignores, because they are written between a records commit and the check.
- The kept directory is not in that list, yet it is written the same way:
  - fixer and fix-review reports are copied during a row;
  - ask copies are written during any ask update;
  - the landing record and index row are written during Finalize.
- A kept file written after the last status commit can count as dirty and stop the next resume or re-step.
- Decision D1 asks that a kept file "never counts as a dirty path"; the diff covers that only in `PathsOutsideRunRecords`.
- Fix: add `shedrun.KeptDirRel()` to the list, with a doc-comment line.
- Unverified: I did not read how the check consumes this list.

**F2 — LOW, scope.** `internal/loomcli/driftwiring.go:395`
- `loomRecordsDirs` lists the records paths loom writes during a row (run directory, usage directory, friction).
- The kept directory is a records path loom now writes during landing and ask rows, and it is not listed.
- Fix: add `underAnchor(shedrun.KeptDirRel())`, unless the list is meant to cover only what the drift capture compares.
- Unverified: I did not read the capture's use of the list, so the severity may be lower.

No throwaway repositories created.

**Tool calls (2 used):**
1. A multi-grep to find every `Merge` implementer and caller, the `runFixReview` callers, the `Deps` and `ParentReviewFiles` constructors, the docs naming report verbs, and the other readers of the usage directory path. My context lacked these.
2. Read `memberLandingDeps` in `landingdeps.go`, to see whether queue members get `KeptDir`. Also grepped for doc statements that parent-review is never tracked, and for report specs. Read `driftwiring.go:380-398`, `preflight.go:15-50` and `sharedbootstrap.go:192-210` to judge the lists in F1 and F2.
