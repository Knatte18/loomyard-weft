```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to the board entry's goal points and found no scope findings.

**Decisions.** The answer key is the decision record alone. Its `## Goal` holds two goal points, and the record has no `Added after Discussion` entries.
- **G1:** the orch's resume names the run directory it reattaches to.
- **G2:** the orphan sweep keeps that directory.

**Per change:**
- **C1** — `internal/orchengine/state.go`: new `State.RunDir` field (`run_dir`). Traces to G1: the persisted state needs the directory before a resume can name it.
- **C2** — `internal/orchcli/start.go`: `startedSession.RunDir`; `runnerSessionStarter.StartSession` fills it from `run.RunDir()`; `relaunchStrand` saves it with `next.RunDir`. Traces to G1: every launch records its directory.
- **C3** — `internal/orchcli/start.go`: `launchOrch` passes `st.RunDir` to `resumeOrch`, which sets `spec.ResumeRunDir`. Traces to G1; this is the core change.
- **C4** — `internal/orchcli/start.go` `adoptStrand`: clears `RunDir` together with `SessionID`. Forced by C1: a directory left behind would name another run's launch.
- **C5** — `internal/shuttleengine/rundir.go` `sweepOrphans` takes a `keep` parameter; `run.go` `sweepOrphansOpportunistic(spec.ResumeRunDir)` passes it from `Runner.start`. Traces to G2.
- **C6** — doc changes in `internal/orchengine/doc.go`, `internal/shuttleengine/doc.go`, the `sweepOrphans` and `sweepOrphansOpportunistic` doc comments, and the `run_test.go` file header. Forced by C1–C5, whose behaviour these docs describe.
- **C7** — tests:
  - `enginedispatch_test.go` and `rundir_test.go` call-site updates: forced by C5's signature change.
  - New `TestRunner_Start_SweepKeepsTheResumedRunDir`: forced by C5.
  - `start_test.go` fake field and the assertions added to `TestStart_ResumesTheRecordedSession`: forced by C2 and C3.

**Per decision:**
- **G1** is built by C1, C2 and C3, with C4 as the edit C1 forces.
- **G2** is built by C5. The entry frames "the orphan sweep" as F1's, that is `Runner.start`'s sweep, which runs before Prepare. C5 keeps the directory in that sweep.

**Findings:** none. Every change traces to a goal point or is an edit a traced change forces, and both goal points are built. The commits carry no `Pattern-Departure:` trailers, and the scope trace needs none.

Tool calls: none. I created no throwaway repositories.
