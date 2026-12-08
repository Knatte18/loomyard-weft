```yaml
lens: code-affected-set
outcome: reported
```

Task: review the diff through the code-affected-set lens, covering everything outside the changed lines that the changes force.

**Affected set per change**

1. **New kept file `_lym/kept/description.md`, written by `shedrun.KeepDescription`**
   - Status-commit staging (`commitRunStatus` landingdeps.go:1095, `statusCommitPathspec` wiring.go:133): covered, because the whole kept dir is staged.
   - Archive listing and extract (`reportengine/landed.go` `keptRecordsAtTag`, `extractedSubtrees`): covered, because both walk the whole kept dir.
   - Index row kept list (`loomcli/landingindexrow.go:83-93` `keptRecordPaths`): not covered.
   - Rule doc `pattern/PATTERN-run-records.md:27-35` (kept records and their one writer each): not covered.
   - Lock path through `lock.TrackedFileLockPath` (PATTERN-lym-files): covered.
2. **Empty-landing line owed whatever `beam.land_notice` reads, classed hand-back**
   - `dobbyengine/doc.go`, `beamsetting`/`config.go` key docs, `template.yaml`, the landnotice.go header: covered.
   - `LandNoticeState.Class` doc (landnotice.go:34-35): not covered.
   - `hubevents/event.go:77-78,84` `ClassHandBack` and `ClassLanding` docs: not covered.
   - `docs/overview.md:2275`: not covered.
   - Orch stencil `contracts/orchrole/orch-role.md:261-271`: not covered.
3. **Notice line gains a kept-path suffix**
   - `TestLandNotices` rows: covered.
   - No other asserter of the line text found.
4. **`RunView.KeptDescription`, filled in battencli**
   - Only reader is `landNoticeLine`: covered.
5. **Commit messages and trailers**
   - Root-Cause of 387bc0ba matches the code.
   - Root-Cause of eff0c482 does not hold (finding 1).

**Findings**

1. **BLOCKING · design** · commit eff0c482 (Root-Cause trailer), also `_lym/landing/summary.md` opening paragraph
   - Summary: the trailer says Finalize "kept nothing of the run's change description, the one place such a run's report lived". That defect does not exist:
     - The darn writer's commit decorator already commits the landing dir, `summary.md` included, into the run's records.
     - The archive tag carries it, and `lym report landed --slug <slug> --extract <dir>` restores it.
     - So the new Finalize copy duplicates a record already tracked, and the change description's claim that the description "stayed only in the records worktree" is false.
   - Evidence: `internal/loomcli/darnwiring.go:212` (`Commit: func() error { return commitDescription(l) }`); `internal/loomcli/wiring.go:511-513` (commits `LandingDirRel()`); `internal/loomshed/darnwrite.go:138-139`; `internal/reportengine/landed.go:248` (`extractedSubtrees` includes `LandingDirRel`); `internal/reportcli/landed.go` Long text.
2. **MEDIUM · consistency** · `contracts/orchrole/orch-role.md:262,271`
   - Summary: the orch's own instructions still say a landing is reported only when `beam.land_notice` reads on, and that "that report asks for nothing". Only the motif Sketch line is named as the exception, so the orch is told nothing about the new hand-back empty-landing line or what to do with the kept description it names.
   - Evidence: orch-role.md:261-263 and :271.
3. **MEDIUM · consistency** · `pattern/PATTERN-run-records.md:27-35`
   - Summary: the "Kept run records" rule lists every tracked kept record and its one writer. The diff adds a new tracked kept record and a new writer (`shedrun.KeepDescription`) without updating the list.
   - Evidence: PATTERN-run-records.md:28-34.
4. **LOW · consistency** · `internal/hubevents/event.go:77-78,84`
   - Summary: `ClassHandBack`'s doc names only the halt, the run that ended without landing and the motif Sketch. `ClassLanding`'s doc says "the notice of a run that landed, bar a motif run's Sketch line". Both are now wrong for an empty landing's line.
   - Evidence: event.go:77-85.
5. **LOW · consistency** · `internal/dobbyengine/landnotice.go:34-35`
   - Summary: the `LandNoticeState.Class` doc still says hand-back only for an unlanded run and a motif Sketch line, leaving out the empty landing's line that `rememberRuns` now classes as hand-back.
   - Evidence: landnotice.go:35 against landnotice.go:154-156.
6. **LOW · consistency** · `docs/overview.md:2275`
   - Summary: "The line of a run that ended without landing and a motif run's Sketch line are hand-backs" leaves out the empty landing's line, which is now a hand-back.
   - Evidence: overview.md:2272-2275.
7. **LOW · consistency** · `internal/loomcli/landingindexrow.go:83-93`
   - Summary: `keptRecordPaths`, the index row's list of the kept records a run holds, enumerates kept subdirectories and the landing record but not `description.md`. A run that kept the description therefore has an index row that does not list it.
   - Evidence: landingindexrow.go:86-93.

I created no throwaway repositories.

**Tool calls**

1. Grep of docs, contracts and pattern for `land_notice`, empty-diff and kept-description wording: the manifest held no docs or stencils.
2. Grep of `hubevents` class constants, `stopclass`, the index row's kept list and the PATTERN-run-records kept section: these readers of the changed class and file shape were not in the manifest.
3. Read of orch-role.md:258-275, overview.md:2268-2285, event.go:74-86 and PATTERN-run-records.md:25-38: needed the exact wording of the affected docs.
