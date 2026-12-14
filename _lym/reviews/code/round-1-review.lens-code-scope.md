```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens. I map the diff's changes to the Goal points of the decision record.

**Decisions.** The record has no Plan and no `Added after Discussion` entries, so the decisions are the Goal points of the board entry:
- G1: Under `immediate`, a note the operator, the orch or a run files goes to triage at once.
- G2: An intake pass's notes wait until the intake agent concludes. They then go to triage together, as one line, at once, under every cadence but `off`.
- G3: The same holds for a driver run or any other agent that files notes in a burst: its notes go as one line once it ends.
- G4 (Seen): A note the intake agent filed waited 40 minutes under `batch`, as if a run in flight had filed it. This is the reported defect.

**Changes in the diff, each with what it traces to.**
- C1, the intake mark. `markIntakeFiled` (`internal/dobbyengine/intake.go:244-259`), its call in `triageStep` (`triage.go:307-309`), and the `NoteView.Issues` field with its wiring (`dobbytriage.go:124`). Traces to G2.
- C2, holding a run's notes under every cadence. `waitsForItsFiler` with `Cadence != off` (`triage.go:92-99`) and the rename of `FilingRunInFlight` to `FilerInFlight`. For the intake notes it traces to G2. For a run's notes it traces to G3, but it holds every run, not only a run that files in a burst (finding S1).
- C3, a run's notes going at once once it ends. `FiledByRun` field and wiring (`triage.go:84-85`, `dobbytriage.go:125`) and the `FiledByRun` branch in `triageLineGoes` (`triage.go:265-267`). Traces to G3.
- C4, text updates: `docs/overview.md`, `dobbyengine/doc.go`, `beamcli/doc.go`, `template.yaml`, `beamsetting.go`. Forced by C1–C3.
- C5, tests: `intake_test.go` (the renamed case and the new case), `dobbyintake_integration_test.go`, `triageagent_test.go`. Forced by C1–C3.

**Goal points, each with the changes that build it.**
- G1: none. C2 runs against it for run-filed notes (finding S1).
- G2: C1, C2, and the existing `LineOwed` path.
- G3: C2 and C3.
- G4: none. No change names or removes the cause of the reported wait (finding S2).

**Findings**

- **S1. MEDIUM, scope. `internal/dobbyengine/triage.go:96-99`** (`waitsForItsFiler`), with `internal/beamcli/dobbytriage.go:125-126`.
  - Under `immediate`, every note any run's agent files now waits until that run ends, for up to `beam.triage_batch_min` (240 by default).
  - The Goal says a note "a run files is triaged at once" under the hub's `immediate`. It keeps the wait for "a driver run or any other agent that files notes in a burst".
  - The diff draws no line between a run that files in a burst, such as a driver run, and any other run. `FiledByRun` is set from any `filed_by` stamp (`dobbytriage.go:125`, `taskguard.go:25-38`).
  - Ordinary runs' notes are therefore held, which contradicts G1.
  - Evidence: decision-record Goal, `## Idea` lines 1-5.
  - The other reading: one could take every run's agent as "an agent that files notes in a burst". Because of that ambiguity this should go to the parent as a decision rather than be fixed by revert.

- **S2. MEDIUM, scope. `internal/dobbyengine/intake.go:244-259`.**
  - The Seen point reports a note the intake agent filed that waited 40 minutes under `batch` "as if a run in flight had filed it". The diff never identifies or removes that wait's cause.
  - The intake strand is named `&lt;shortname&gt;:intake`, with no slug (`intakeagent/agent.go:28,180`; `agentname.Parse` gives a two-segment name). `stampFiledBy` therefore stamps no `filed_by` on its notes (`taskguard.go:25-29`), so the old run-in-flight hold could not have held that note.
  - The new mechanism adds a hold for intake notes. It does not explain or remove the observed 40-minute stall.
  - No commit carries a `Root-Cause:` trailer (`git log` of the range: one commit, fa1b9cc3d, with no trailers). The summary does not address the cause either.
  - Evidence: decision-record Goal `## Seen`; commit fa1b9cc3d message.

I found no unrequested scope: every change traces to G2 or G3, or is an edit those changes force. No `Pattern-Departure:` trailers are present.

**Tool calls**
- grep `internal/shedrecipe` and `internal/boardengine` for a driver recipe or run kind. My context did not show whether "driver run" names a distinct kind the diff could have keyed on. Nothing was found.

No throwaway repositories were created.
