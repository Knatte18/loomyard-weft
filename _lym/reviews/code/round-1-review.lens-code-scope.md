```yaml
lens: code-scope
outcome: reported
```

Lens: code-scope. I traced each change in the diff to the goal point it builds, then checked each goal point for a change that builds it.

**Decisions.** The answer key is the decision record alone. It has no `Added after Discussion` entries. Its goal points under `## Idea` (decision-record.md:18-37):
- **G1:** add a new `orch-choice` row with cells `operator`/`operator`/`orch, reports`; its report line names the option taken and why.
- **G2:** the row's text names the steps kept for the operator: `lym tenter approve` and other steps needing the operator's terminal or hands, releasing a task in the operator's own pane, and a choice that widens agent reach.
- **G3:** `orch-role.md` looks the row up before asking. At `full` an uncovered step reads as `orch, reports` unless G2 keeps it; at `off` and `halts` it stays `operator`.
- **G4:** the `orch-role.md` line on another hub defers to the `other-hub` row alone.
- **G5:** notes by type label:
  - **G5a:** `bug` and `enhancement` notes need nothing new.
  - **G5b:** `feature` notes stay the operator's at every level.
  - **G5c:** a `research` note with no open `depends_on` is promoted and released by the orch at `full`.
- **G6:** a landed `research` task files one follow-up note of type `feature`, naming the report and the findings that ask for a decision; that note waits for the operator.
- **G7:** the table's contract tests take the new row.

**Per change:**
- **C1:** the `orch-choice` row (actions.go `ActionOrchChoice` const, `actionOrder` and table entry) plus its overview table row (overview.md:2546). Traces to G1 and G2; G2 only in part (finding 1).
- **C2:** the orch-role.md autonomy bullets (look up first, report the option and why, `orch-choice` covers choices and uncovered steps, excluded steps stay the operator's). Traces to G3, and G1's report line. G3's `full`-only fallback is expressed through the row's cells, which is equivalent.
- **C3:** orch-role.md:23, the `other-hub` line. Traces to G4.
- **C4:** the `feature-note` row (actions.go, the overview row), `operatorKeepsFeature` in triage.go with its `covered` and `sweepCandidates` edits, and the triage docs. Those docs are README, overview.md:1051-1052, 2358-2359 and 2417, and dobbyengine doc.go. The stencils are the triage-agent template, the draft-offer instruction, role-triage.md and board-policy.md. Traces to G5b. The new row is forced by PATTERN-autonomy-table: a site whose action the table lacks gets a row.
- **C5:** the text edits to the `release-draft` and `task-from-note` rows, in actions.go and the overview. Forced by C4.
- **C6:** the `research-note` row (actions.go, the overview row) and the board-policy research bullet. Traces to G5c, only in part (finding 3).
- **C7:** the follow-up passage in darn-fragment-report.md, the darnengine doc.go lines, and overview.md:2360-2361. Traces to G6, only in part (finding 2).
- **C8:** the stopclass_test rows for `feature-note`, `research-note` and `orch-choice`. Traces to G7.
- **C9:** the intake_test.go and triageagent_test.go feature-note assertions. Forced by C4.
- Every change traces to a goal point or is forced by one; there is no unrequested scope.

**Per decision:**
- G1: C1, C2
- G2: C1 (partial), C2
- G3: C2
- G4: C3
- G5a: nothing needed
- G5b: C4, C5, C9
- G5c: C6 (partial)
- G6: C7 (partial)
- G7: C8

**Findings:**

1. **MEDIUM, design.** The `orch-choice` row names a command that does not exist.
   - **Location:** `internal/stopclass/actions.go:417` (row text), also `docs/overview.md:2546`.
   - **Problem:** G2 asks the row to name `lym tenter approve` (decision-record.md:22). The row names `lym tender approve` instead, and `lym tender` has only `pause`, `resume`, `revive`, `status` and `reap` (tendercli/cli.go:129-472). The real command is `lym tenter approve`: README.md:173, docs/tenter-network.md:109, overview.md:784 and shuttleengine/doc.go:69 all use it.
   - **Fix:** name `lym tenter approve` in the row text and in the overview row.

2. **MEDIUM, scope.** G6 is only partly built: the follow-up note reaches only darn runs with `darn.report_dir` set.
   - **Location:** `contracts/stencils/darn/darn-fragment-report.md:14-19`.
   - **Problem:** the passage sits in the darn report stencil, which `reportPassage` leaves out when `reportDir == ""` (internal/darnengine/spec.go:245-246). A task labelled `research` that runs another recipe (motif, raddle), or a darn profile with no `report_dir`, therefore never files the note. G6 asks for it on every landed `research` task (decision-record.md:34-35). The docs state it unconditionally, which overclaims (overview.md:2360, internal/darnengine/doc.go:33).
   - **Fix:** carry the note to every run of a `research`-labelled task, or narrow the docs to say which runs file it.

3. **MEDIUM, scope.** G5c is only partly built: at `full` a research note still goes to the triage agent, not the orch.
   - **Location:** `internal/dobbyengine/triage.go:321-332` (`sweepCandidates`).
   - **Problem:** G5c says the orch promotes and releases a `research` note with no open `depends_on` itself (decision-record.md:33). The diff adds the row and a board-policy rule (board-policy.md:40-41). But at `full` the sweep still hands such a note to the triage agent, which may make it a `motif` task. The diff's own sweep test keeps `research-note` in the sweep listing with recipe `motif` (triageagent_test.go:413-419). The sweep checks no `depends_on`, and no path brings the note to the orch.
   - **Fix:** settle which writer owns research notes at `full`. Either keep them out of the sweep and route them to the orch, or reword the row and the board-policy rule to what the code does.

Tool calls: none; my inherited context already held every file the trace needed. No throwaway repositories were created.
