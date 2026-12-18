```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens. I traced each change in the diff to the board entry's Goal points and listed what is unrequested or missing.

**Decisions** (decision record alone; the record has no `Added after Discussion` entries):
- **G1:** when the dobby starts a triage line on a triage strand that is already live, it checks that the agent took the line.
- **G2:** it starts the strand again when the agent stays idle with the line undelivered.

**Changes, each traced to a decision:**
- **C1. Read whether a deferred prompt line started a turn.** This is `shuttleengine.Runner.PromptTaken` plus its `startprompt.go` header line and its `shuttleengine/doc.go` line. It traces to **G1**, the reading of whether the agent took its line; the doc lines are forced by the new method.
- **C2. Wire the reading into the dobby.** This is `beamcli` `runnerAgentShuttle.LineUndelivered`, which combines `PromptTaken` with `SessionIdle`, plus `dobbyTriageAgentDeps` and the `beamcli/doc.go` line. It traces to **G1** ("took the line") and **G2** ("stays idle"); the doc line is forced.
- **C3. Restart an idle agent whose line is undelivered.** This is the `TriageAgentDeps.LineUndelivered` seam, `restartUndeliveredTriageAgent`, the `concludeTriageAgent` call before the deadline, the `triageLineGrace` and `triageLineRestarts` constants, the daemon fields in `loop.go`, and the file header and doc-comment lines. It traces to **G2**. The two-minute grace makes "stays idle" concrete. The cap of two restarts bounds the restart; it is a design choice inside G2, not a new behaviour.
- **C4. The new `TestTriageAgent` subtest, its fake's `undelivered` field, `wire`, and the test file header line.** These are forced by C3.
- **C5. Commit `063ca64`.** It removes the five `dobbyengine/doc.go` lines that `eb61f11` added, so the net diff there is zero. It is forced by the file-length cap and adds no scope.

**Decisions, each with the changes that build it:**
- **G1:** C1 and C2, called from C3. The "already live" condition is not built as a condition; see the finding.
- **G2:** C3, with C2's idle reading.

**Findings:**

1. **LOW, class `scope`.**
   - **Location:** `internal/dobbyengine/triageagent.go:190-193` and `restartUndeliveredTriageAgent` at 214-254.
   - **Summary:** G1 scopes the check to a line started "on a triage strand that is already live". The diff instead runs the check on every standing triage agent before its deadline, and the change description neither names nor explains the widening.
   - **Evidence:** `concludeTriageAgent` calls the restart whenever no report is written (`triageagent.go:191-192`), with no test of how the strand came up. `triageagent.Start` always launches through `RunnerShuttle.StartNamed`, which "launches spec in a fresh window" (`internal/triageagent/shuttle.go:28-35`). Each start also gets a new timestamped attempt directory (`internal/triageagent/agent.go`, `record.Dir`), so shuttle's resume-by-output-files (`internal/shuttleengine/run.go:567-569`) never puts a start onto an earlier session. No triage start ever lands on a strand that was already live, so the qualifier as written could never fire. The generalization looks like what makes the fix work, but `_lym/landing/summary.md` never says the check covers every agent, or why.
   - **Fix:** add a line to the change description stating that the check covers every triage agent and why: every start opens a fresh strand, so an "already live" condition would never fire. Or narrow the check to that condition if the parent rules the literal reading.

No other unrequested change, and no decision left unbuilt.

Tool calls:
1. Searched `internal/shuttleengine/run.go` and `internal/triageagent` for resume and live-strand handling in a start. My context showed that `Start` opens a fresh window, but not whether shuttle's resume could put a start onto an existing session.

I created no throwaway repositories.
