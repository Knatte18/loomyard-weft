```yaml
lens: code-scope
outcome: reported
```

Task: map each diff change to the decision that asks for it, and each decision to its changes (lens code-scope).

**Per change → decision**
- `lymdirs` `KeptDirName`, `KeptAsksDirName` and `KeptLandingFixerDirName`, `shedrun/kept.go` (`KeptDir`, `KeptDirRel`), the `statusCommitPathspec` entry, `PathsOutsideRunRecords`, the `seedWeftArtifactExcludes` line, their tests, the `docs/overview.md` rows and the `lymdirs/doc.go` and `shedrun/doc.go` edits → D1.
- `loomcli.commitRunStatus` staging the kept directory → D1, and D5 (the landing record and row must ride Finalize's own commit).
- `burlerengine/parentreview.go` (`ParentReviewFiles.Kept`, `updateParentAsks`, seed and restore, `keepParentAsks`), its `doc.go` edit, `parentreview_test.go`, the integration test and the `testmain` second-process hook → D3, as narrowed by the parent's 2026-12-02 entry. The diff adds no PR-findings parts.
- `shedrun.KeepLandingReport`, `landingshed.keepLandingReport`, the `fixerrun.go` and `fixreview.go` hooks (with the `entry` parameter), `Deps.KeptDir` and their tests → D4.
- `shedrun/landing.go` (`LandingRecord`, `IndexRow`, writers, `ParseIndexRow`) and `landing_test.go` → D5.
- `landingshed/landingrecord.go` (`keepTaskTip`, `settleLanding`, `writeIndexRow`), the hooks in `finalize.go`, `finalize_batch.go`, `finalize_queue.go` and `finalize_pr.go`, `Deps.FindLanding`, `Deps.CommitTime` and `Deps.IndexRowBase`, `loomcli/landingindexrow.go` and `landingdeps.go`, and `finalize_landingrecord_test.go` → D5, including the parent's kept-tip exception entry.
- `fabricengine.FindLanding` and `CommitTime`, and `TestFindLanding` → D5 (the no-record rule and the squash fallback).
- `pullrequest.Merge` returning the SHA, plus the `prkit`, `pairteardown` test, `prprreview_test` fake and `envkit` `nilLegal` edits → D5 (the GitHub merge commit), forced edits.
- `builderCallCap` 2001→2005 (`Loosened-Check` trailer) and the `landingshed` allowed-imports entry (`Loosened-Check` trailer) → forced by D5 and D4 tests and imports.
- `gitrepo.TreeEntriesUnderDirAtRevision` → D6 (symlinks and submodules listed as skipped).
- `reportengine/landed.go`, `reportcli/landed.go`, their tests, the `reportcli` and `reportengine` `doc.go` edits, the `allowedImports` additions and `rounds_test` `keptFiles()` → D6, and the D1 criterion that convergence ignores the kept directory.
- `PATTERN.md`, `PATTERN-run-records.md` and `PATTERN-pair-remote.md` → D7 and the declared PATTERN changes. Both declared texts match the diff. No diff adds an `archive/` tag deletion.
- `PATTERN-sole-parsers.md` entry → forced by `PATTERN-sole-parsers`, since D5 adds a parser. No finding.

**Per decision → builders**
- D1: `lymdirs`, `kept.go`, `wiring.go`, `loomengine/config.go`, `recordsgit.go`, `commitRunStatus`.
- D2: dropped by the parent's entry, and no change builds it. That is correct.
- D3: `parentreview.go`.
- D4: `fixerrun.go`, `fixreview.go`, `KeepLandingReport`.
- D5: `landingshed`, `shedrun/landing.go`, `loomcli/landingindexrow.go`, `FindLanding`, `pullrequest.Merge`.
- D6: `reportengine/landed.go`, `reportcli/landed.go`, `TreeEntriesUnderDirAtRevision`.
- D7: `PATTERN-pair-remote.md`. `cleanupremotewarp.go` already deletes nothing, so no code change is needed.
- Arbiter entry on F20 and F21: built by the exclude line (via `mutateGitExclude`) and by the ancestry check in `parentHoldsCommit`.
- Parent's protected-branch entry: nothing built, as intended. The test has no protected-refusal row.

**Findings**

1. MEDIUM, scope. Location: `internal/landingshed/finalize.go` (`pushParent`, the `writeIndexRow` call near line 1223). Summary: D5 asks that a held parent merge's archive replace the landing record with the commit the no-record rule finds on the reset branch, and that the row be written after that archive. The diff shows no `settleLanding` call on the archive path. It adds only the `landUnderLock` merge, `landHeld`, `landPrefix` and `mergeOnGitHub` call sites, and it writes the row in `pushParent` without showing the ordering against the archive. The decision's "after an archived parent merge" rule may be unbuilt. Unverified: I did not read the archive code in `finalize.go`, so the existing code may already call `recordLanding` there with `settleLanding` reachable through it. Evidence: the `finalize.go` hunks at 719–735 and 1219–1226 in `006-internal-landingshed-part1.diff`; Notes for the plan writer, "again after an archived parent merge".
   Fix: confirm that the archive path settles the record before `pushParent` writes the row. If it does not, add a `settleLanding` call there and a test row.

No other change lacks a decision. No unrequested scope found.

Tool calls: none; the inherited context sufficed. No throwaway repositories created.
