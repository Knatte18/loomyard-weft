# Card 4 — kept-landing-fixer-reports

**Create:**
- `plan:internal/shedrun#KeepLandingReport` -> `func KeepLandingReport(keptDir, row string, entry int, kind string, content []byte) (string, error)`
- `plan:internal/shedrun#LandingReportFixer` -> `const LandingReportFixer = "fixer"`
- `plan:internal/shedrun#LandingReportFixReview` -> `const LandingReportFixReview = "fix-review"`
- `plan:internal/landingshed#keepLandingReport` -> `func keepLandingReport(deps Deps, row string, entry int, kind, reportPath string, last fs.FileInfo) fs.FileInfo`

**Edit:**
- `internal/landingshed#fixerSession`
- `internal/landingshed#fixerSession.judge`
- `internal/landingshed#runFixReview` -> `func runFixReview(deps Deps, gate verifyGate, row string, entry int, baseline, head, capReason string) (fixReviewOutcome, error)`
- `internal/landingshed#Finalize.judgeFixerChange`
- `internal/loomcli#landingDeps`
- `internal/landingshed#TestFixerRun_Outcomes`
- `internal/landingshed#TestFinalize_GateAndFixer`

**Extends:**
- `internal/landingshed#Deps`

**Uses:**
- `plan:internal/shedrun#KeptDir`
- `plan:internal/lymdirs#KeptLandingFixerDirName`
- `internal/landingshed#fixerRunFixture`
- `internal/landingshed#newFinalizeGateFixture`
- `internal/state#WriteFile`
- `internal/shedrun/doc.go`
- `internal/landingshed/doc.go`
- `internal/loomcli/doc.go`
- `internal/battencli#TestWire_EverySeamFilled`
- `internal/loomcli#TestLandingDeps_EveryFieldPopulated`
- `internal/loomcli#TestWire_BeamRecipe`
- `internal/loomcli#TestWire_DarnRecipe`
- `internal/loomcli#TestWire_EverySeamFilled`
- `internal/loomcli#TestWire_SamplerRecipe`
- `internal/testkit/envkit#TestFullEnv_FillsEverySeam`
- `internal/testkit/envkit#TestNilSeams_ReportsExactPaths`
- `internal/testkit/envkit#TestNilSeams_SkipsNilLegalPaths`

**Intent:** D4: every landing fixer turn's report and every fix review's report is copied into the kept directory's landing fixer subdirectory, never replacing a copy.

- `shedrun.KeepLandingReport` writes content as `<row>-e<entry>-<kind>-<seq>.md` in `keptDir`'s `lymdirs.KeptLandingFixerDirName` subdirectory, through `state.WriteFile` (lock `lock.TrackedFileLockPath`), and returns the path. `seq` is the next free number from 1 for that row, entry and kind, read from the names the subdirectory holds, so a copy made after the attempt record was removed, a turn was given back or a review round reset never meets an earlier copy's name. It never writes over a name that stands.
- `Deps` gains `KeptDir string`: the told absolute kept directory, staged by the run's status commit. Empty keeps no copy, as for struct-literal tests. `landingDeps` sets it to `shedrun.KeptDir(l)`.
- `keepLandingReport` copies the file at reportPath through `shedrun.KeepLandingReport` and returns the report's `fs.FileInfo` as copied; last is the one an earlier call returned, nil for none, and a report whose modification time and size equal last's is skipped. An absent report or an empty `KeptDir` copies nothing. A failed copy is logged at Warn and never changes the turn's verdict, since the report is a record, not the run's state. `runFixReview` passes nil, since each review session writes its report once.
- `fixerSession.judge`, after its `decided` early return, copies the turn's report (`s.outcome.reportPath`, row `s.run.row`, entry `s.rec.Entry`, kind `shedrun.LandingReportFixer`) before it judges the tree, the report and the gate, so the copy is made whatever the verdict and before a re-prompt or halt. The turn-time halt path copies too, since the copy comes first. It covers Parent-Align's and Finalize's fixer alike, which share the loop.
  A turn that left the report as the previous turn's copy found it is not copied again: `fixerSession` keeps the report's modification time and size at its last copy, and `keepLandingReport` skips a report whose `os.Stat` answers both unchanged. So a dirty turn that rewrote no report adds no stale copy, while a turn that rewrites the same bytes still gets its own copy, since the rewrite moves the modification time.
- `runFixReview` takes the row entry and, once the session ran (after the start-failure and run-error returns), copies `reportPath` with kind `shedrun.LandingReportFixReview` before it judges the outcome, so an approval, a rejection, a no-verdict and a changed end each keep the report the session left. Its one caller, `Finalize.judgeFixerChange`, passes `rec.Entry`.
- Bound: a turn that never reaches the gate check, a session killed before it, or a lym process killed before the copy leaves that report uncopied, as D4 states.

Tests:
- `TestFixerRun_Outcomes` (tier 0) sets the fixture's `deps.KeptDir` to a temp directory. Its row "a failing gate re-prompts, and the last turn's failure is spent" asserts two fixer copies of the row's entry with sequence 1 and 2 (D4's first criterion). A new subtest beside the table, since a table row runs one `setup` and one `run`, runs three fixer runs in one row entry: a first run whose turn escalates and gives its turn back, a second after the attempt record is removed (`RemoveFixerAttempts`), and a third. It asserts each run's copy stands unchanged and the copies are numbered 1, 2 and 3: neither a given-back turn nor a removed record renumbers or overwrites a copy (D4's second criterion). Adds under 0.2 s.
- `TestFinalize_GateAndFixer` (tier 0) sets `KeptDir` in its fixture; its subtest "a rejection the fixer answers is judged again, and the review's approval lands it" asserts two fix-review copies, the rejected report and the approved one (D4's third criterion). Adds under 0.05 s.
- `KeepLandingReport`'s sequence allocation is pinned through the two rows above, at the landing surface that relies on it; no shedrun test of its own is added.

The fields `landingDeps` sets keep `TestLandingDeps_EveryFieldPopulated` passing unchanged.

**ImpactSummary:** One new told field on `Deps` set in one wiring function; `runFixReview` has one caller, re-signed on this card; the fixer gate and fix review only gain a copy step that never changes a verdict.

**Commit:** 4: Keep every landing fixer and fix review report in the kept directory
