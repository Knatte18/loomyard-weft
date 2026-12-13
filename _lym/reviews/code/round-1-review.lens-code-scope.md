```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to the Goal points of the decision record and checked whether any goal point has no change building it.

**Decisions.** The answer key is the decision record alone. Its `## Goal` holds the points below, and it has no `Added after Discussion` entries.

- **G1:** where the `release-draft` row gives the orch the release, the triage line asks the orch to release each task it makes in the same step.
- **G2a:** the waits the draft offer would name are set first, including each open task that shares a module label with the note and runs or stands released.
- **G2b:** the waits also include each other draft from the same line that shares a module label.
- **G3:** the line names those waits, so the orch need not work them out.
- **G4:** the draft offer still covers drafts made outside triage, and every level where the row reads `operator`.

**Per change → decision**

- **C1** `internal/dobbyengine/triage.go`: `orchReleases`, `releaseAsk`, and the release branch in `triageLine` and `sweepLine`. Traces to G1.
  - The hand-on line reuses `triageLine` and `sweepLine` (`triageagent.go:513-515`), so it is covered by G1 too.
  - The sweep line is a `[dobby triage]` line, so G1 covers it.
  - Each note's `Cells` overrides are read alongside its level, which follows the cell overrides PATTERN-autonomy-table requires. This is not scope widening.
- **C2** `triage.go`: `releaseWaits`, and the new `waits` parameter of `triageItems`. Traces to G2a, G2b and G3.
- **C3** `triage.go`: the `NoteView.ModuleLabels` and `ModuleWaits` fields. In `internal/beamcli/dobbytriage.go`, `triageNotes` now computes them, and `hubTriageDeps` loads the board vocabulary. Traces to G2a and G3; it supplies the data C2 needs.
- **C4** `internal/dobbyengine/triageagent.go:251`: passes `false` to the new `triageItems` parameter. Forced by C2's signature change.
- **C5** `contracts/orchrole/role-triage.md` and `contracts/stencils/autonomy/autonomy-kind-triage.md`: the same-step release instruction for the orch. Traces to G1, G2a, G2b and G3 (the orch's side of the line's ask), and keeps G4 through their "Otherwise" branch.
- **C6** `internal/stopclass/actions.go`: the `ActionReleaseDraft` doc comment and the row text. Forced by G1, since the row now also covers a release the line asks for.
- **C7** `docs/overview.md`: the `[dobby triage]` paragraph and the rendered row. `internal/dobbyengine/doc.go`: the line bullets. Both forced by C1, C2 and C6 making these texts stale.
- **C8** Tests:
  - `intake_test.go`: the `OneLinePerLevelEachAskingItsOwn` assertions and the new `AReleaseDraftCellAtOperatorKeepsTheDraftOffer` subtest.
  - `triageagent_test.go`: the expected wording changed.
  - `dobbyintake_integration_test.go`: the label, the `ModuleWaits` row and the new `triageNotes` signature.
  - All forced by C1, C2 and C3.

**Per decision → changes**

- **G1:** C1, C5, C6.
- **G2a:** C3 (`ModuleWaits`), C2, C5.
- **G2b:** C2 (`releaseWaits`, older notes only), C5.
  - This is an ordering of the goal's "each other draft from the same line": a pair of notes gets one wait, not two. Mutual waits would form a cycle, which the board refuses.
  - The change description's design decisions state this choice. I don't count it as a scope departure.
- **G3:** C2 and C3. The line words each wait in the note's item.
- **G4:**
  - C1's else branch keeps the draft-offer wording wherever the row is not `orch` for every listed note.
  - Drafts the triage agent makes still go through the draft offer, since C4 keeps the agent's prompt free of waits.
  - Drafts made outside triage are untouched, because `autonomyengine` is unchanged.
  - The new subtest covers the override case.

**Findings:** none. Every change traces to a Goal point or is forced by one that does, and every Goal point is built by at least one change.

**Tool calls:** none. I created no throwaway repository.
