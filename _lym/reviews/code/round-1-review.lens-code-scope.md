```yaml
lens: code-scope
outcome: reported
```

Lens: code-scope. Task: map each change in the diff to the decision that asks for it, and each decision to the changes that build it. The answer key is the decision record alone (no `_lym/plan`), so the goal points come from `## Goal` plus the `Added after Discussion` entries.

**Goal points and Added entries**
- **G1:** `internal/triageagent` (new) holds the agent's prompt, spec and start, taken out of `internal/dobbyengine`.
- **G2:** `lym board triage start` (new), with its payload, record, refusals and left-out notes.
- **G3:** The dobby concludes the agent from the record. This covers the deadline, the owed and mailed hand-on marks, the ended mark `checkTriageStrand` reads, the older build's records, and no triage agent entry of its own.
- **G4:** Until the module lands, the dobby's triage step runs the verb as a child where `note-to-task` answers `module`. The hand-on goes out by today's path.
- **G5:** `lym board release-offers` (new), with offers compared by `revised`.
- **G6:** The offer step reads the verb as a child and converts stored fingerprints to first-read `revised` values.
- **G7:** Code facts: the `dobbyengine` import allowlist gets a line for `internal/triageagent`.
- **A1:** F25 (D8 stands; the module promotes and releases through the triage agent).
- **A2:** Operator-only steps at `full` reach the operator by Slack and a board note.
- **A3:** F13 (arbiter clause wording in D2; "Change no code rule for this").

**Changes and what they trace to**
- **C1:** New `internal/triageagent` (`agent.go`, `items.go`, `shuttle.go`, `doc.go`, `testmain_test.go`, `agent_test.go`). Prompt, spec, writes and `Items`/`NoteWaits` are removed from `dobbyengine/triageagent.go` and `triage.go`. → G1.
- **C2:** `triageagent/record.go`, `verb.go`, and `boardengine/triageguard.go`, which drops the record I/O and adds `Ended`. → G2 and G3.
- **C3:** `boardcli/triagestart.go`, `cli.go` (group wiring and PreRunE skip), `doc.go`, `export_test.go`, `payload_test.go` row, `triagestart_integration_test.go`. → G2.
- **C4:** Supporting edits forced by C3:
  - `intakestart.go`: `resolveIntakeModel` generalised to `resolveModel`.
  - `battencli/dobbywire.go`: `TriageShuttle`.
  - `hubgeom/dobbygeom.go`: `TriageAgentDirPath`.
  - `beamcli/dobbytriage.go`: exported `TriageNotes`.
  - `dobbyengine`: `TriageReleases`, `NoteView.TriageNote` and `StartLeavesOut` exported.
- **C5:** The `dobbyengine` conclusion rewrite: `standingTriageAgent`, `endTriageAgent` marking `Ended` first, `Mailed`, `Remove`, `markListed`/`markSwept`, and `State.TriageAgent` retyped to read the older entry. Tests and `doc.go` updated with it. → G3.
- **C6:** `triage.go` `postTriage`/`sweepStep` call the verb via `Agent.Start` and handle each refusal kind and left-out notes. Also `beamcli/dobbyagents.go`, the new `beamcli/lymchild.go`, and the `dobbydeps.go` and `dobbyintake_integration_test.go` signature edits. → G4.
- **C7:** `autonomyengine/release.go` `PlanReleases`, exported `ReleaseOffer`/`ReleasePlan` with `Revised` and `DependsOn`, `revisedKey`, `isDigest`. → G5 and G6. `DependsOn`, `Drafts` and `Parked` are forced, because the module no longer reads the board itself.
- **C8:** `boardcli/releaseoffers.go`. → G5.
- **C9:** `autonomyengine/module.go`: the `ReleaseOffers` seam replaces `Board` and `Beam`. `beamcli/dobbyautonomy.go`: `readReleaseOffers` replaces `moduleBoard`. `module_test.go`, `module_quiet_test.go`, `release_test.go` and `autonomyengine/doc.go` updated. → G6.
- **C10:** `dobbyengine/seam_enforcement_test.go` allowlist line. → G7.
- **C11:** Edits forced by stale references:
  - `retrocli/cli.go` and `boardcli/triagelisting.go` move to `triageagent.BoardListing`, because `boardengine.ReadTriageRecord` was removed.
  - `shuttleparity/producers_test.go` follows the moved `Spec`/`Prompt`.
  - `docs/overview.md` follows the changed behaviour.
  - `pattern/PATTERN-sole-parsers.md` lists the new parser.
- **C12:** `triageWorktree` refuses a worktree that is neither the prime nor a beam. → none: D8 lists no such refusal (see F1).
- **C13:** The payload's `level` is optional and defaults to the worktree's own level. → G2. D8 says the payload carries the line's level and does not forbid a default, so this is not a finding.

**Decisions and the changes that build them**
- G1 ← C1, C11
- G2 ← C2, C3, C4, C13
- G3 ← C2, C5
- G4 ← C6
- G5 ← C7, C8
- G6 ← C7, C9
- G7 ← C10
- A1 ← nothing to build: the diff's triage agent releases only its own tasks and the module offers the rest. Consistent.
- A2 ← none (see F2).
- A3 ← nothing to build ("Change no code rule for this"). Consistent.

**Findings**

- **F1 — LOW, scope.** `internal/boardcli/triagestart.go:509-529` (`triageWorktree`) adds a refusal D8 does not list: a worktree that is neither the prime nor a beam. D8's bound lists the refusals as: unconcluded record, off the owner machine, run agent's session, worktree level not running the module, and no note left. `_lym/landing/summary.md` admits this under Design decisions ("The verb also refuses a worktree that is neither the prime nor a beam"), and no commit carries a trailer for it.
  - Fix: either drop the refusal, or keep it and have the parent record it. It is defensible, since no dobby concludes an agent in such a worktree, but no decision licenses it.
  - Evidence: `005-internal-boardcli.diff:509-529`; `decision-record.md:72-84`.

- **F2 — MEDIUM, decision.** No change builds the `Added after Discussion` entry "Operator-only steps at full reach the operator, never only the orch" (`decision-record.md:143-147`): Slack plus a board user note naming the exact commands, and the waiting run held. The entry concerns operator-only steps such as `lym tenter approve`, which sit outside the D8 board path this part's Goal names. It most likely belongs to another part of the same discussion.
  - Fix: leave the code as it stands and defer to the run's parent, which confirms which part carries this entry or files it as a board note.
  - Evidence: `decision-record.md:16-22,143-147`; no hunk in diff pieces 001–014 touches tenter, Slack or operator notes.

Tool calls:
1. `ls _lym/ _lym/plan` — to confirm whether a plan exists, which decides whether the answer key is a plan or a decision record alone. My context did not show this.

No throwaway repositories created.
