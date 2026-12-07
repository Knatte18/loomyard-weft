```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens. I traced each change in the diff to the goal points of the board entry.

**Decisions.** The answer key is the decision record alone. Its `## Goal` is the board body, and the record has no `Added after Discussion` entries.
- **G1 (What was seen):** a piecer sent to a stalled run nudges its agent with `lym creel post`, then reads `lym creel log` for the reply, so an agent is spent on a lookup.
- **G2 (Idea):** a lym-side nudge-and-await step, in the dobby or in the piecer verbs. Lym posts the nudge, waits a bound, and reads and judges the reply itself.

**Changes and what they trace to:**
- **C1** – `stopclass` row `ActionNudgeAwait` and its `TestDecide_ActionRows` row (`internal/stopclass/actions.go`, `stopclass_test.go`). Traces to G2. PATTERN-autonomy-table requires a table row for the new lym action.
- **C2** – the dobby's nudge-and-await step: `internal/dobbyengine/nudge.go`, plus the `knockoff.go` wiring (`chaseStall`, `carryNudge`, the `KnockOffState.Nudge` and `KnockOffDeps.Nudge`/`NudgeReply` seams, `holdKnockOffs`, `sameKnockOffs`). Traces to G2.
- **C3** – `rowAgents` in `loop.go` and `activityStamp.agent` in `runnotice.go`, which pick the agent to nudge. Forced by C2.
- **C4** – `creelcli.GoClient.ReplyOutcome`. Traces to G2: lym reads the reply itself.
- **C5** – `beamcli/dobbycreel.go`, which wires `Nudge` and `NudgeReply`. Traces to G2. Moving the `Questions` seam out of `dobbydeps.go` and lowering its ratchet entry in `cmd/lym/filelength_test.go` is forced by PATTERN-file-length, since a file on the ratchet list may not grow.
- **C6** – piecer stencil and `role-chases.md`: the line already carries the reply, so neither reads the creel log or nudges again. Traces to G1.
- **C7** – the `docs/overview.md` paragraph and the `dobbyengine/doc.go` section. Forced by C2.
- **C8** – `TestPiecer_TheDobbyNudgesTheAgentBeforeAPiecerTakesAnIdleStall`. Forced by C2.

No change lacks a trace.

**Decisions and the changes that build them:**
- **G1:** C6, and C2 for idle and row-overrun chases only. The piecer's own nudge-then-read path is left as it was (see finding 1).
- **G2:** C1, C2, C4 and C5. The reply's text is not judged in Go (see finding 2).

**Findings:**

1. **MEDIUM – scope.** `internal/dobbyengine/piecer.go:81`. The piecer's own nudge-then-read path, which G1 describes, is unchanged. The piecer `nudge` verb is still `lym creel post &lt;agent&gt; "&lt;text&gt;"`, and the stencil still sends the piecer to `lym creel log` for what agents said (`contracts/stencils/beam/beam-template-piecer.md:31`). A piecer that takes a run notice (the quiet notice stays with the piecer at `full`, per `_lym/landing/summary.md`) still nudges and reads the journal. So does a piecer on a driver, arbiter, gate, verify or unsettled stall, or on a stall that still stands after the dobby's nudge. The diff adds a dobby pre-step only for idle and row-overrun chases (`nudge.go:62-64`, `nudgeTakesStall`). G2 allows the step "in the dobby or the piecer verbs", but the agent spent on a lookup, the cost G1 names, remains everywhere else. The summary files the quiet-notice part as a follow-up note, but the record has no `Added after Discussion` entry that narrows scope that way.
   - Fix: give the piecer's nudge a lym-side await-and-read, or bring the other piecer-taken stops under the dobby's nudge. Otherwise defer to the parent for a ruling that narrows scope.

2. **LOW – scope.** `internal/dobbyengine/nudge.go:409-453` (`nudgeFirst`, `nudgeOutcome`). G2 asks lym to "read and judge the reply itself". The diff reads the reply, but judges only whether the run moved. A reply never ends the wait (`nudge.go:447`), so a stall that stands goes on to a piecer, which judges the reply text (`nudge.go:462-479`; summary: "quoted for the piecer or the orch to weigh"). When the reply gives a clear outcome but the stall stands, an agent is still spent to judge it.
   - Fix: classify the reply in Go where it settles the stop. Otherwise defer to the parent for a ruling that judging by run movement satisfies the goal.

Tool calls:
- One grep of the piecer verb table in `internal/dobbyengine/piecer.go` and of `beam-template-piecer.md`. My context had the diff hunk of the stencil but not the piecer `nudge` verb's text, which I needed to tell whether the piecer's own path changed.

Throwaway repositories created: none.
