```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to the board entry's goal points.

**Decisions.** The decision record holds the board entry alone. It has no `Added after Discussion` entries, and its other sections are empty.
- **G1:** render a request pointer only when the hub or a released task sets its key, read from the hub config and the board.
- **G2:** find the next largest sections an orch rarely needs at start, and move them to files read on demand.

**Changes, each with the decision it traces to:**
- **C1 traces to G1.** `internal/orchcli/rolerequests.go` drops `settablePerTask`. It adds `releasedRunSettingsAt`, `releasedRunSettings`, `mayStillSendMail`, `profileRunSettings`, `releasedRunTurnsOn`, `settingAt` and `valueOn`, and changes `roleRequests`.
- **C2 is forced by C1.** These edits restate what `Requests` now reads and pin it: the doc comments in `paths.go`, `state.go`, `orchrole.go` and `doc.go`; the `orch-role.md` header comment; and `TestReleasedRunSettings_TurnARequestOnOnlyForAReleasedTaskOfTheOrchsBeam` in `rolerequests_test.go`.
- **C3 is forced by C1.** It adds the `request_unpointed` condition: `requestUnpointedMarker` and its fill in `internal/orchengine/prompt.go`, the conditional line in `orch-role.md`, and the assertion in `prompt_test.go`.
  - The goal does not ask for it in words. It is needed because the pointers are now read from the board when the role renders, so a task released after that render could send mail the role has no pointer for.
  - Before this diff every pointer rendered, so that mail always had one. The fallback line keeps that guarantee under G1's change.
- **C4 traces to G2.** It creates `role-run-calls.md` (Escalations from a child, Questions from a run's agents, Fixing a run, Which role can do what) and `role-findings.md` (Where a finding goes, Changing the orch rules), both taken from `orch-role.md`.
- **C5 traces to G2.** It creates `role-chases.md` and `role-cold-agents.md` from `role-autonomy.md`, and moves A drained beam into `role-beams.md`.
- **C6 is forced by C4 and C5.** These are the new pointers and cross-references:
  - the `orch-role.md` file list (new entries, `[beam drained]` added to the beams line, the intake line's "which you never start on your own");
  - Notices now naming `role-chases.md`;
  - Investigating a stop and the Working rules strand-limits line now naming `role-run-calls.md`;
  - the trimmed orch rules paragraph;
  - the one-line pointer in `role-autonomy.md`;
  - the cross-references in `role-intake.md`, `role-chases.md` and `role-cold-agents.md`;
  - the opening sentence ("lym posts `[beam drained] &lt;slug&gt;`…") and header comment in `role-beams.md`;
  - the new `//go:embed` lines and `OnDemand` entries in `contracts/orchrole/orchrole.go`.

**Decisions, each with the changes that build it:**
- **G1:** C1, with C2 and C3 as the changes it forces.
- **G2:** C4 and C5, with C6 as the changes they force.

**Findings:** none. Every change traces to G1 or G2 or is an edit a traced change forces, and both goal points are built. The range carries no `Pattern-Departure:` trailer, and none is needed.

Tool calls: none.
