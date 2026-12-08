---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: handler
    location: internal/landingshed/landingrecord.go#keepDescription
    summary: "The Finalize copy rests on a false premise: the darn writer's commit decorator already commits _lym/landing/summary.md into the run's records, and its archive tag carries it, so the kept description.md duplicates a tracked record, commit eff0c482's Root-Cause trailer names a defect that does not exist, and the notice points the orch at the duplicate without naming how to read it once the worktree is gone."
    fix: "Drop the copy. Remove keepDescription and the landingrecord.go header line about it; in internal/landingshed/finalize.go#recordLanding restore the early-return condition to RecordLanding == nil && RecordLandedSize == nil and drop the keepDescription call (keep emptyDiff computed once); remove the added KeptDir doc line in internal/landingshed/deps.go, the added lines in internal/lymdirs/dirs.go KeptDirName and the internal/shedrun/kept.go header, and keptDescriptionFileName, KeptDescriptionRel and KeepDescription from internal/shedrun/kept.go (and its path import if unused); drop the kept-description assertions, the KeptDir assignment, the added doc line and the io/fs import from TestFinalize_RecordsWhetherTheLandedDiffIsEmpty. Make the notice name the description the writer already committed: in internal/battencli/dobbyreads.go set the RunView field from the landing directory's summary path, filepath.ToSlash(filepath.Join(loomengine.LandingDirRel(), summaryparser.FileName)) (unverified: battencli imports neither loomengine nor summaryparser today, so the fixer checks no import cycle results), rename the field and its doc in internal/dobbyengine/passes.go to say it is the run's committed change description, and in landNoticeLine word the suffix as '; its change description is in the run's records as <path>; lym report landed --slug <slug> --extract <dir> restores it'. Update the two TestLandNotices rows' expected line and fixture value to match. Rewrite _lym/landing/summary.md so it no longer claims the description stayed only in the records worktree, and land the change in a new commit whose Root-Cause trailer names the real defect: the empty landing went unreported unless beam.land_notice read on, and nothing told the orch where the committed description lives. If the fixer keeps the copy instead, PATTERN-run-records.md's kept-records list and loomcli/landingindexrow.go#keptRecordPaths must name it, and the Merge danger blast radius must cover the landing."
  - id: F2
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: contracts/orchrole/orch-role.md:262
    summary: The orch's instructions still say a landing is reported only when beam.land_notice reads on and that the report asks for nothing, with only the motif Sketch line excepted, so the orch is not told that an empty landing's line now always comes as a hand-back or what to do with it.
    fix: "In contracts/orchrole/orch-role.md under ## After landing, add a bullet beside the motif Sketch bullet: an empty landing's line, sent whatever beam.land_notice reads, says none of the run's work reached its parent branch and where its change description is; read it (through the command the line names) and file what it reports, such as a study's findings, on the board. Adjust the sentence 'A landing that succeeds is reported only by the landing notice, sent when the task's beam.land_notice reads on' so it does not contradict that bullet."
  - id: F3
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: internal/runprofile/template.yaml:97
    summary: "The board entry's point that a bench or study run's report should land as a file is built by no change; the change description defers to darn.report_dir's passage, but the docs profile the reported run used sets no report_dir, so that passage never reaches such a run."
    fix: "The run's parent chooses: accept the gap and leave the point for a board note, or build it, for example by giving the docs profile's darn row a report_dir in internal/runprofile/template.yaml (and the same default in internal/configsync/testdata where it mirrors the template), so a docs-profile darn run is told to commit its report as a file. Either way, correct the change description's Design decisions bullet, which implies the existing passage covers the reported case."
  - id: F4
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/hubevents/event.go:77
    summary: "Docs that enumerate the hand-back and landing classes still leave out the empty landing's line, which rememberRuns now classes as a hand-back: ClassHandBack and ClassLanding in hubevents/event.go, LandNoticeState.Class in dobbyengine/landnotice.go:34-35, and docs/overview.md:2275."
    fix: "Add the line of a landing that changed nothing on its parent branch to ClassHandBack's doc and to ClassLanding's 'bar' clause in internal/hubevents/event.go, to the LandNoticeState.Class doc in internal/dobbyengine/landnotice.go, and to the hand-back sentence at docs/overview.md:2275."
---

### [BLOCKING] The kept copy duplicates a description the run's records already hold

**Location:** `internal/landingshed/landingrecord.go#keepDescription`, with `internal/shedrun/kept.go`, `internal/battencli/dobbyreads.go:427` and commit eff0c482.

**Issue:** Darn-Write's commit decorator runs `commitDescription` (`internal/loomcli/darnwiring.go:212`), which commits `loomengine.LandingDirRel()` with `summary.md` into the run's records (`internal/loomcli/wiring.go:511-513`), and `internal/loomshed/darnwrite.go:138-139` runs that commit on every non-empty output.
The archive tag carries the landing directory, and `lym report landed --slug <slug> --extract <dir>` restores it (`internal/reportengine/landed.go:248`, `internal/reportcli/landed.go`).
So the report the board entry describes was never deleted with the worktree; it was in the run's records, and what was missing was word to the parent and a pointer to it.
The diff adds a second tracked copy at `_lym/kept/description.md`, the Root-Cause trailer of eff0c482 names a defect that does not exist, and the change description's opening claim that the description "stayed only in the records worktree" is false.
The notice then names the duplicate's worktree-relative path in "the run's records", with no verb to reach it once the pair is torn down, and names it even when the copy failed (the code-correctness lens's LOW, folded in here).
Keeping the copy would also leave `pattern/PATTERN-run-records.md`'s kept-records list and `keptRecordPaths` stale and the Merge danger blast radius too narrow.

### [MEDIUM] The orch's instructions contradict the new always-sent empty-landing line

**Location:** `contracts/orchrole/orch-role.md:262`

**Issue:** The orch role says a successful landing is reported only when `beam.land_notice` reads on and that the report asks for nothing; only a motif run's Sketch line is named as sent whatever the setting reads.
The diff makes an empty landing's line a hand-back sent whatever the setting reads, so the orch's instructions no longer describe what it receives or what it should do.

### [MEDIUM] No change makes a study run's report land as a file

**Location:** `internal/runprofile/template.yaml:97`

**Issue:** The board entry expects that "a bench or study run's report should land as a file".
The change description leaves this to `darn.report_dir`'s prompt passage, but the reported run used the `docs` profile, whose darn row sets no `report_dir` (`internal/runprofile/template.yaml:96-100`), and an empty `report_dir` asks for no report file (`internal/darnengine/template.yaml:7`).
Whether to build this point or leave it is the parent's call.

### [LOW] Class docs omit the empty landing's hand-back line

**Location:** `internal/hubevents/event.go:77`

**Issue:** `ClassHandBack`, `ClassLanding`, `LandNoticeState.Class` and `docs/overview.md:2275` each list which notice lines are hand-backs, and none names the empty landing's line the diff now classes as a hand-back.
The diff updated `dobbyengine/doc.go` for the same fact but left these.

## Rejected

- code-correctness LOW, `battencli/dobbyreads.go:427` names a kept file that may not exist: folded into F1, whose fix points the notice at the description the writer row commits.
- code-affected-set BLOCKING on eff0c482's Root-Cause trailer: the same defect as F1, deduplicated there.
- code-affected-set MEDIUM, `PATTERN-run-records.md` kept-records list, and LOW, `keptRecordPaths` omits `description.md`: both follow from the duplicate copy F1 removes; F1's fix names them for the case the copy is kept.
- code-affected-set LOW findings on `LandNoticeState.Class` and `docs/overview.md`: merged into F4.
- code-scope LOW, the mail goes only once dobby sees the run past Land: the entry licenses the mail-only answer, and with the description already in the run's records a late line loses nothing.
- Focus item on `usageLockSuffix` reuse: the same suffix already guards the other kept records (`kept.go:80`, `landing.go:97`); no defect.
- Focus item on test economy: the two new `TestLandNotices` rows need different lookup fixtures and mirror the motif pair; no finding.
