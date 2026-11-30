```yaml
lens: code-scope
outcome: reported
```

Task: trace each change in the diff to the board entry's goal points (code-scope lens).

**Decisions.** The record has no `Added after Discussion` entries, so the decisions are the board entry's goal points:
- **G1:** the operator decision that the line must never say "waiting on nothing" while the run waits on something.
- **G2:** for a running run, show what `lym loom status` shows under `waiting`: the gate and how long it has run, the agent the row waits on, and so on.
- **G3:** say "waiting on nothing" only when the run is truly idle; otherwise name the current row and what it does.

**Per change:**
- **C1**, a running run with no note now reads `running <row>, waiting on no gate, lock, verify or agent` (`checklist.go` `checklistWaitLine`, `StateRunning` branch, and the `checklistNoWaitSource` const). Traces to G1 and G3.
- **C2**, a failed hook call is drawn as `running <row>, wait unreadable: <err>` (the `waitErr` field, the `checklistPoll` hunk, the `renderChecklist` call). Traces to G2 and G1: a hook failure in the pane no longer hides the wait.
- **C3**, a paused run reads `paused, waiting on a resume[: <reason>]` (the `StatePaused` branch and `checklistWaitResume`). Traces to G1 and G3.
- **C4**, a blocked or failed run with an empty activity wait reads `<state> at <row>, waiting on a resume` (the `fmt.Sprintf` fallback). Traces to G1 and G3.
- **C5**, the `checklist` help text and the doc comments on `checklistInput`, `checklistPoll` and `checklistWaitLine`. Forced by C1–C4.
- **C6**, the expected strings in `TestRenderChecklist`, its two new rows, and the `RunningHookFails` row in `TestChecklistPoll_WaitLineKeepsTheNoteText`. Forced by C1–C4.

**Per decision:**
- **G1:** C1, C2, C3, C4. C1 builds it only in part; see F1.
- **G2:** C2 only. Nothing in the range makes the pane show the agent the row waits on, and nothing reaches the observed case where the pane drew no note while status drew one; see F1 and F2.
- **G3:** C1, C3, C4. C1 names the row but not what it does; see F3.

No change lacks a decision, so there is no unrequested scope, and no `Pattern-Departure:` trailer is in the range.

**Findings**

F1. MEDIUM, scope. The "the agent the row waits on" part of G2 is not built.
- Location: `internal/loomcli/checklist.go`, the `StateRunning` branch of `checklistWaitLine`, and the `checklistNoWaitSource` const.
- G2 asks the line to show the agent the row waits on. The diff adds no source for that.
- The only agent source in the hook is `shuttleWaiting`, and the shuttle marker records only `gate <entry>`, `background shells` or `held`.
- So when a row's agent is mid-turn, the fallback still says "waiting on no … agent". The tests even assert `running Code-Bouncer, waiting on no gate, lock, verify or agent` for an agent row.
- Evidence: `internal/shuttleengine/waitmark.go:35-43`, `internal/loomcli/reviewstatus.go:157-172` and `:197-212`, and the `checklist_test.go` diff hunk at `@@ -521`.

F2. MEDIUM, scope. G2's observed case, where status gave `Finalize: verify running …` but the pane drew no note, is not reached by any change except when the cause was a hook error.
- Location: `internal/loomcli/checklist.go`, `checklistPoll`.
- The board entry says the pane's `waitNote` is not the text status prints.
- Both paths call `reviewWaitingFor` on a `lymcwd.Resolve`d location, and the range does not change that wiring.
- If the pane's hook returns an empty note rather than an error, the observed Finalize case now reads `running Finalize, waiting on no gate, lock, verify or agent`. That is still false while a verify runs.
- The summary's claim that the error path covers "a hook that fails in the pane but not in `lym loom status`" is a guess at the cause, not a trace of it.
- Evidence: the decision record, lines 6–12; `checklist.go:136` and `:172-183`; `arm.go:479`; `shedverbs/status.go:148-153` and `:263-271`.

F3. LOW, scope. G3 asks the line to name the current row "and what it does". C1 names the row, then states only what the run is not waiting on.
- Location: `internal/loomcli/checklist.go`, the `StateRunning` fallback return.
- Evidence: the decision record, line 21, and the diff's `+	return "running " + status.CurrentProducer + ", " + checklistNoWaitSource`.

Tool calls: none; my context already held everything this lens needed.
