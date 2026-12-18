```yaml
lens: code-affected-set
outcome: reported
```

code-affected-set lens: what the diff's changes force outside the lines it touches.

**Per change, the set found, covered or not:**

1. **`TriageAgentDeps.LineUndelivered`, the new field, and the new type `TriageLineReading`.**
   - `internal/beamcli/dobbyagents.go:39` builds the field: covered.
   - `internal/dobbyengine/triageagent_test.go:85` wires it: covered.
   - `internal/dobbyengine/intake_test.go:178` builds the struct without it. A nil field restarts no agent, so that test's behaviour is unchanged: covered.
2. **The restart of an undelivered agent: `restartUndeliveredTriageAgent`, `finishUndeliveredRestart`, the branch in `concludeTriageAgent` and the new daemon fields.**
   - The `internal/dobbyengine/doc.go` triage-agent passage (around lines 934–938) gained the restart line: covered.
   - The `internal/dobbyengine/doc.go` sweep passage ("Once it settles or its hand-on posts, State.Triage.SweptAt takes its notes") is still true: covered.
   - The `internal/dobbyengine/triageagent.go` file header and the `concludeTriageAgent` doc comment were updated: covered.
   - The `triageagent_test.go` header was updated: covered.
   - `State.Triage.LineOwed` at `internal/dobbyengine/triage.go:161` ("a concluded agent … owes a line") still fits a restarted agent: covered.
   - `Record.Ended` at `internal/triageagent/record.go:54` ("the concluder ended the agent") and `TriageRecord.Ended` at `internal/boardengine/triageguard.go:23` are still true: covered.
   - The refusal text in `internal/boardcli/triagestart.go:277-293` is unaffected: covered.
   - The triage-agent passage of `docs/overview.md` (lines 2625–2660) is **not covered**: see F1.
3. **`Runner.PromptTaken`, new and exported.**
   - Its only caller is `internal/beamcli/dobbyagents.go:49`: covered.
   - The `internal/shuttleengine/doc.go` line and the `startprompt.go` file header were updated: covered.
   - PATTERN-test-only-code holds, since the function is reached from `main` through beamcli: covered.
4. **The `sendsignals.go` refactor, adding `promptTurnMatch` and `turnStartMatchedIn`.**
   - Callers are `promptTurnStartedSince` (used by `internal/shuttleengine/run.go:1078`), `turnStartMatchedSince` and `startprompt.go:60`.
   - Behaviour is unchanged: covered.
5. **`beamcli/doc.go`, the added line about the triage seams reading the line.** It matches the wiring: covered.
6. **Commit messages and departures.**
   - The first commit carries a `Root-Cause:` trailer.
   - No commit carries a `Pattern-Departure:` or `Loosened-Check:` trailer.
   - The directive declares no PATTERN change, so there is nothing to land: covered.

**Findings:**

- **F1. Severity LOW, class `consistency`, location `docs/overview.md:2649-2660`.**
  - **Summary:** the overview's triage-agent passage still lists only settle, escalate, unreadable report and deadline as the ways the dobby ends a triage agent. It says nothing of the new restart of an agent whose idle session never started its line, which ends the strand and removes the record with the notes unmarked.
  - **Evidence:** `docs/overview.md:2651-2652` ("which the verb writes at the start and the dobby removes once it has concluded the agent. The dobby marks the record ended before it stops the strand") and `docs/overview.md:2659` ("An escalate, an unreadable report and the deadline hand the line on to the orch").
  - **Fix:** add one sentence there saying the dobby restarts, up to a cap, an agent whose idle session never started its line, with its notes left fresh.

Tool calls:
1. Grep for `TriageAgentDeps{` constructors, docs naming the triage agent, callers of the signal helpers, and the restart and deadline lines of `dobbyengine/doc.go`. My context did not have the callers or the docs outside the diff.
2. Read the triage-agent lines of `docs/overview.md`, `dobbyengine/doc.go` lines 925–970 and the triage lines of `beamcli/doc.go`, to check the docs describing the agent's lifecycle.
3. Read `docs/overview.md` lines 2625–2660. This is the overview's triage-agent passage, which the diff does not touch.
4. Read the doc comments of `Record.Ended`, `TriageRecord.Ended` and `LineOwed`. The restart writes these fields, and my context did not have their docs.

No throwaway repository was created.
