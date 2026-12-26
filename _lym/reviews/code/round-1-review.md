---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: handler
    location: internal/loomrecipe/darnrecipe_test.go#TestNewDarn_Routing
    summary: "The new halt is tested only against a hand-written changed-path list, which PATTERN-test-stand-ins forbids, and no test runs the row over the real reader taskChangedPaths."
    fix: "In internal/loomrecipe/darnrecipe_test.go, remove from TestNewDarn_Routing the `changed` variable, the `env.TaskChangedPaths` override, the block from `check := rows[loomshed.NameNoChangeCheck].Producer` through the loop over the reason's wanted substrings, and the `context` import. Keep the edge and entry gate assertions. In internal/loomcli/historyfamily_pairhub_test.go, add the verdicts to the end of the existing subtest DarnDepsBranchWork, with no new test function: build `loomshed.NewNoChangeCheck(loomshed.NameNoChangeCheck, taskChangedPaths(location))` and call it with context.Background(). The branch then changes task-after-merge.txt and solver.txt, so want shedengine.Stuck with Halt set, a reason that holds both names, `way forward:` and `lym loom resume`, and does not hold parent-progress.txt, which the merged parent tip brought. Then remove both files in one commit in hub.PairCodeWorktree(slug) with gitkit.Git (`rm`, then `commit -m`), call the producer again and want shedengine.Done. Import context, loomshed and shedengine there, and name the check in the doc comment of historySubjectsStep. Leave the never-called fillers in envkit and the shedrecipe fixture. Unverified: that the moved assertions fail when the halt is broken, and that internal/loomcli stays within its time and cost budget."
  - id: F2
    severity: MEDIUM
    class: design
    origin: "lens:code-correctness"
    location: internal/runprofile/template.yaml:122
    summary: "The profile evaluation sets no_change but leaves report_dir to the hub, so on a hub that sets darn.report_dir the writer is told to commit a report and the new row then halts the run for it."
    fix: "In internal/runprofile/template.yaml, change the evaluation profile's darn line to `darn: {writer: \"opus[medium]\", no_change: true, report_dir: \"\"}`. In internal/runprofile/runprofile_test.go, add `\"report_dir\": \"\"` to the EvaluationProfile row of TestTemplateDarnOnlyProfiles. In internal/runprofile/doc.go, say beside the sentence on `darn.no_change` that the profile also empties `darn.report_dir`, so its writer is asked for no committed report."
---

The row, its setting and its place in the recipe do what the board entry asks.
Two things need a change: how the halt is tested, and one hub setting that works against the profile.

### [BLOCKING] The halt is tested against a scripted path list, and the real reader is untested

**Location:** `internal/loomrecipe/darnrecipe_test.go`, `TestNewDarn_Routing`

**Issue:** The test fills `env.TaskChangedPaths` with a function that returns a variable, then asserts the row's Done and Stuck from it.
In production `internal/loomcli/darnwiring.go:245` fills that seam from `fabricengine` over real git.
`PATTERN-test-stand-ins` counts "a function in a seam field" as a stand-in, says that when another module fills the seam in production "the fake simulates that module", and ends with "No change adds a stand-in this rule forbids."
A violation of a listed constraint is BLOCKING by this round's rules, whatever its size.

The gap it hides is real.
The change description says that no test runs the row against a real git branch.
A wrong base in `taskChangedPaths` would let an unreviewed commit land, or halt a clean run for the parent's changes, and every test would still pass.
`TestHistoryFamily_OverAPairHub` already builds the needed state: a pair with a merged parent tip, a merge record and task commits.
The check fits there as assertions.
`TestDossierFile_FilesTheWholeReportOrHaltsWithItKept` has the same kind of fake, but it stood before this diff.

### [MEDIUM] A hub's `darn.report_dir` tells an evaluation to commit what the new row halts on

**Location:** `internal/runprofile/template.yaml:122`

**Issue:** The profile's darn block sets only `writer` and `no_change`, so a hub's `darn.report_dir` stays in force.
`reportPassage` (`internal/darnengine/spec.go:313`) adds the report passage whenever that directory is set and `darn.dossier` is off.
The passage tells the writer to commit the report on the task branch, and No-Change-Check then halts the run.
`board-policy-evaluation-spec.md` says its own rule to commit nothing wins, so a writer that follows it passes.
The shipped default is empty, so only a hub that sets the key is affected.
The lenses code-correctness and code-affected-set both reported this, at MEDIUM and LOW.
It is MEDIUM because the profile now contradicts its own guard and the cost is a halted run.

## Focus entries

- **What an evaluation run is told to commit:** `darn.report_dir` is F2.
  The verify gate can also ask for commits: its cold fixer clears a failing gate, and the writer is re-prompted to fix what is left with new commits.
  A commit made that way is unreviewed too, so the halt is the right result. Not a defect.
- **What the changed-path set holds:**
  - With no merge record, the base is the merge base with the local parent branch, so commits only the parent has are left out.
  - With a record, it is the merge base with the merged tip, so a parent merged by an earlier Finalize pass is left out.
  - A run with no origin record gets an error and never a pass.
  - The way forward of the halt works: the row stays entered across a resume, and the net diff is empty once the removal is committed.
- **Changes the check never sees:** Finalize's fixer and a commit made while the run is halted at a landing row come after it.
  A goto cannot skip the row, since it only moves a run back.
  The row comment claims only the commits made before the landing rows, which holds, and the entry asks about the evaluator's own commit.
  The run can write the setting in its local layer; see the rejected item on the key's category.
- **Lists and texts:** none was missed, and none now states something false.
- **`darnRowPhases`:** it still checks what it says.
  The replaced `legacyFrictionReflectRow` entry was one of two, the other still ends the list, and the row count and phase sums are unchanged.
- **Coverage of the path from profile to gate:** the profile's value, the entry gate and the wired seam each have a test.
  The real reader has none, which is F1.

## Rejected

- code-correctness 2, the "transient" way forward on every read failure: the wording matches Dossier-File's, the run stops without passing, and the Darn-Write row's branch commit read (`internal/loomshed/darnwrite.go:302`) uses the same base, so a pair with no origin record meets that failure earlier.
- code-affected-set 2, the header of `darnrecipe_test.go`: F1 moves the verdict assertions out of that file, which leaves the header true.
- `darn.no_change` as `CategoryNone` where PATTERN-config-layers describes a guard key: a guard key is closed to the local layer, where a run profile's values are written, so the profile could not set it. The review budget keys that turn the perch off are `CategoryNone` as well.
- `Env.TaskChangedPaths` as a row's own `Env` field: the rule in PATTERN-shed-recipe-registry is about config values, and this is an injected reader like `RaddleFile` and `DossierFile`.
