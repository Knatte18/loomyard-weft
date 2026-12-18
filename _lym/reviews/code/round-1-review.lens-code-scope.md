```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens. I traced each change in the diff to the Goal points of the decision record.

**Decisions** (the record has no `Added after Discussion` entries):
- **G1**: when the dobby starts a triage line on a triage strand that is already live, it checks that the agent took the line.
- **G2**: when the agent stays idle with the line undelivered, the dobby starts the strand again.

**Changes → decision**
- **C1** `internal/shuttleengine/startprompt.go` `Runner.PromptTaken`, plus the `sendsignals.go` split into `promptTurnMatch` and `turnStartMatchedIn`, plus one line in `shuttleengine/doc.go`. Traces to G1: this is the reading of whether the line took. The refactor and the doc line are forced by `PromptTaken`.
- **C2** `internal/beamcli/dobbyagents.go` `runnerAgentShuttle.LineUndelivered` and its wiring in `dobbyTriageAgentDeps`, plus one line in `beamcli/doc.go`. Traces to G1, combining "took the line" with "is idle". The doc line is forced by it.
- **C3** `internal/dobbyengine/triageagent.go`:
  - the `triageLineGrace` and `triageLineRestarts` constants, `TriageLineReading` and the `TriageAgentDeps.LineUndelivered` seam;
  - the call in `concludeTriageAgent`;
  - `restartUndeliveredTriageAgent`, `finishUndeliveredRestart` and the file header line;
  - the new fields in `loop.go`.

  Traces to G1 and G2. The grace period, the restart cap, the finish for an ended record and the owed-line rule for sweep versus triage lines are how G2 is carried out, not extra scope.
- **C4** `internal/dobbyengine/doc.go`, the restart bullet. Forced by C3.
- **C5** `internal/dobbyengine/doc.go`, two pairs of sentences merged into one line each (the anchor-change hold and the leftover teardown). The file sits at exactly 1000 lines (`wc -l`), so this is forced by C4's two added lines under `PATTERN-file-length`. The wording is unchanged, so it is no scope finding.
- **C6** `internal/dobbyengine/triageagent_test.go`, the new subtest, the fake's `reading` field and its wiring. Forced by C3.

**Decision → changes**
- G1: C1, C2, C3 (C4 and C6 are forced by them).
- G2: C3 (C4 and C6 are forced by it).
- No decision lacks a change.

**Findings**

1. MEDIUM · decision · `internal/dobbyengine/triageagent.go:199-202` and `:225`
   - **Summary:** the diff runs the undelivered-line check and restart on every triage agent before its deadline. The Goal licenses it only "when the dobby starts a triage line on a triage strand that is already live". The diff drops that condition on the writer's own reading, with no parent ruling.
   - **Evidence:** `_lym/discussion/decision-record.md:15-16` (the Idea's condition). `_lym/landing/summary.md` says "The check covers every triage agent, because each start opens a fresh strand through `StartNamed`, so a condition on an already-live strand would never fire."
   - **Context:** my reading supports the description's claim. `internal/triageagent/agent.go:232` starts every agent through `shuttle.StartNamed`, and `internal/triageagent/shuttle.go:29-30` calls `runner.Start`, which opens a fresh strand. So the literal condition never holds, and the wider check is the only way to cover the Seen case.
   - **Fix:** leave the code as it is and defer this to the run's parent. The parent rules with `lym loom decision rule` on whether "already live" means every started agent. The scope widening is the parent's call, not the fixer's.

No other finding: every hunk traces to G1 or G2, or is forced by a change that does.

No tool calls made. No throwaway repository created.
