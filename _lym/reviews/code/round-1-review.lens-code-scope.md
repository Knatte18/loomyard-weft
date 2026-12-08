```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to a goal point of the board entry, and each goal point to the changes that build it.

**Decisions.** The answer key is the decision record alone. It has no `Added after Discussion` entries, so the decisions are the goal points of the board entry under `## Goal`:
- **G1:** a run whose diff is empty at Describe or PR-Review halts for the parent, or at least mails the parent that nothing lands.
- **G2:** a report kept only in the change description is not lost.
- **G3:** a bench or study run's report lands as a file.

**Per change:**
- **C1: Finalize copies the change description into the kept directory when the landing is empty.** Files: `landingshed/finalize.go` `recordLanding`, `landingshed/landingrecord.go` `keepDescription`, `shedrun/kept.go` `KeepDescription` and `KeptDescriptionRel`. Traces to G2.
- **C2: dobby always owes an empty landing's line, classed as a hand-back.** Files: `dobbyengine/landnotice.go` `rememberRuns`. Traces to G1, the "at least mails" branch.
- **C3: `RunView.KeptDescription`, filled by `battencli/dobbyreads.go`, adds the kept path to the empty-landing line.** Files: `dobbyengine/passes.go`, `landNoticeLine`. Traces to G1 and G2; C1 and C2 force it.
- **C4: docs and comments.** Files: `dobbyengine/doc.go`, landnotice file header, `beamsetting.LandNoticeKey`, `dobbyengine.LandNoticeKey`, `template.yaml` `land_notice`, `landingshed.Deps.KeptDir`, `lymdirs.KeptDirName`, `shedrun/kept.go` header, `landingrecord.go` header. All forced by C1 and C2.
- **C5: tests.** Files: `finalize_test.go` (kept-description assertions), `landnotice_test.go` (two new rows). Forced by C1 and C2.

No change goes without a trace.

**Per decision:**
- **G1:** C2 and C3 build the mail branch. The halt branch is not built, and the record allows that through its "or at least".
- **G2:** C1 and C3. The handler should note one thing: Darn-Write's commit decorator already commits `_lym/landing` through `commitDescription` (`loomcli/darnwiring.go:212`), so whether G2 needed C1 is a correctness question, not a scope gap.
- **G3:** no change builds it.

**Findings:**

1. **MEDIUM · scope · `internal/landingshed/landingrecord.go` (`keepDescription`), with the change description's `## Design decisions`.** No change makes a bench or study run's report land as a file, which G3 asks for.
   - The diff keeps the description in the run's records, not on the parent branch.
   - The change description justifies leaving G3 alone by pointing at `darn.report_dir`'s prompt passage. That passage cannot cover the case the entry reports: the run used profile `docs`, and that profile sets no `report_dir`.
   - Evidence: `internal/runprofile/template.yaml:96-100`. The `docs` darn profile is `darn: {writer: "sonnet[medium]"}` with no `report_dir`; only `research` (line 103) and `driver` (line 108) set `report_dir: "docs/research"`. Also `internal/darnengine/template.yaml:7`, where an empty `report_dir` "asks for no report file".
   - Fix: build G3 for the profile the entry names, for example give `docs` a `report_dir`. Otherwise record why G3 is left out; a deferral to the parent is acceptable, since the record holds no entry that waives G3.

2. **LOW · scope · `internal/dobbyengine/landnotice.go:154-156`.** G1 asks for the halt or mail "at Describe or PR-Review". The diff mails only once dobby sees the run past its Land row, after Finalize, which can be after Worktree-Teardown has started.
   - The entry allows the mail-only branch, so this is a timing difference, not a missing decision. It matters only if C1's copy fails, since the line then arrives after the worktree is gone.
   - Evidence: `landnotice.go:138-143`. A run not `PastLand` is only remembered; a line is decided only past Land.
   - Fix: none required. Either accept it or state the timing in the change description.

Tool calls:
1. Read `internal/runprofile/template.yaml:95-112` to see whether the `docs` profile, which the entry names, sets `darn.report_dir`. My context held only the grep hit lines for the `research` and `driver` profiles.

I created no throwaway repositories.
