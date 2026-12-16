```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. Map each change in the diff to the board entry's goal points and report the scope findings.

**Decisions** (the record holds no `Added after Discussion` entries; the goal points of `## Goal` → `## Idea`):
- **G1**: a note whose `depends_on` names an open entry is triaged like any other note, and its task carries the wait. Only parked notes, `triage_skip` notes and notes waiting on a note stay notes.
- **G2**: the triage agent sets each task's `depends_on` (the notes' waits plus the overlap chains) and releases the task itself, except a `feature` task. The `triage-agent-darn` and `release-draft` rows say so at `full` and stay as they are at `off` and `halts`.
- **G3**: the triage mail to the orch reports what was made and released, and asks nothing.
- **G4**: the rows, the triage role text and the dobby's triage line change together.

**Per change:**
- **C1**: the guard's `waitedNote` check in `judgeTriageCreate` and `judgeTriageRemove`, and the merge carrying its folded notes' `depends_on` (`internal/boardengine/triageguard.go`). Traces to G1.
- **C2**: `TriageRecord.Releases`, `judgeTriageRelease` (refuses `feature`) and the `triageWrites` wording (`internal/boardengine/triageguard.go`). Traces to G2.
- **C3**: `internal/boardengine/doc.go`, the triage strand section. Forced by C1 and C2.
- **C4**: the new and renamed rows in `internal/boardengine/triageguard_test.go`. Forced by C1 and C2.
- **C5**: stencil `contracts/stencils/beam/beam-template-triage-agent.md`, steps 1 and 5, the role line and the refusal line. Traces to G1 and G2.
- **C6**: in `internal/dobbyengine/triageagent.go`: the `triageAgentReleaseWrite` constant, `startTriageAgent` opening the release in the prompt and the record, `triageItems` wording the waits, and the create-write wording that keeps or unions `depends_on`. Traces to G1 and G2.
- **C7**: in `settleTriageAgent`, the `tasks released:` suffix through `triageTasksReleased`, the dropped release ask and the dropped force past batching (`internal/dobbyengine/triageagent.go`). Traces to G3.
- **C8**: rename of `orchReleases` to `triageReleases`, with its doc and the call sites in `internal/dobbyengine/triage.go`. Forced by C6, since the predicate now also gates the agent's release.
- **C9**: the `ActionReleaseDraft` and `ActionTriageAgentDarn` texts and doc comments in `internal/stopclass/actions.go`, cells unchanged. Traces to G2 and G4.
- **C10**: `contracts/orchrole/role-triage.md`: the `[dobby triage-agent]` line asks nothing, the orch's grouping takes notes waiting on a non-note, and the orch's `set-deps` takes the notes' `depends_on`. Traces to G1, G3 and G4.
- **C11**: `docs/overview.md`, the triage agent prose and the two table rows. Forced by C6, C7 and C9.
- **C12**: `internal/dobbyengine/doc.go`, the triage agent bullets. Forced by C6 and C7; this is the "dobby's triage line" text of G4.
- **C13**: the tenter docs moved from `internal/dobbyengine/doc.go` into `internal/dobbyengine/doc_tenter.go` (commit 7ed111d7). Forced by C12: the base `doc.go` held 1000 lines, and C12 would have pushed it over the `PATTERN-file-length` cap. No trailer is needed.
- **C14**: `internal/dobbyengine/triageagent_test.go`, the record and prompt assertion, the new settle row and the `asks` field. Forced by C6 and C7.

**Per decision:**
- G1: C1, C5, C6, C10.
- G2: C2, C5, C6, C9.
- G3: C7, C10.
- G4: C9, C10, C12.

No change traces to no decision, and every decision is built.

**Findings**

1. MEDIUM, class `decision`, at `internal/dobbyengine/triageagent.go:691-694` (constant `triageAgentReleaseWrite`).
   - **Summary:** at `full`, the release write keeps two more kinds of task drafts than G2 allows. G2 and the Idea's opening line ("a note triage takes ends as a released task in the same step, with no hand-off that can stand") allow only the `feature` exception. The prompt also keeps a draft for a task whose body records an operator hold, and for a task that stays in a project other than a done project, a beam or the bundled-fixes project. Such a task waits for the autonomy module's draft offer, which is the standing hand-off the goal removes.
   - **Mitigation:** the operator-hold exception mirrors the `release-draft` row's own text, so it is arguably inside the row G2 names. The project exception has no ground in the goal. `_lym/landing/summary.md` ("Design decisions") records it as the writer's own call, not as a parent correction.
   - **Evidence:** `triageAgentReleaseWrite` at `triageagent.go:691-694`, read in the diff; Goal `## Idea` bullet 2 in `_lym/discussion/decision-record.md`.
   - **Fix:** leave the code in place and defer to the run's parent. The parent rules whether the project exception stands; if it does not, a board note covers it.

Tool calls: none.
