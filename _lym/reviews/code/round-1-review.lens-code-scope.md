```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to the goal points of the decision record, which has no `Added after Discussion` entries, and checked whether every goal point was built.

**Changes → goal point**
1. Settlement-table flips and texts (`darn-from-triage`, `darn-from-note`, `motif-from-note`, `release-draft`, `triage-agent-darn`) and the new rows `tidy-remove-note` and `held-round-hold` (`internal/stopclass/actions.go`, `stopclass_test.go`) → D8, D7, D10. The rendered table in `docs/overview.md` is forced by them.
2. `instructionOf` maps a `lym` verdict to the orch frame (`internal/autonomyengine/item.go`) → forced: the `darn-from-triage` flip would otherwise give a triage agent's hand-on the info frame.
3. Tidy removal: `TidyPromptInput.RemoveNotes`, `tidyRemovesNotes`, the `remove_notes` block in the tidy stencil (`internal/dobbyengine/tidy.go`, `beam-template-board-tidy.md`) → D7. The new wording of the `settleTidy` line, its test and the `doc.go` bullet are forced by D7.
4. The upkeep fragment files dead code as `enhancement` (`beam-fragment-board-tidy-upkeep.md`, `doc.go`) → D9.
5. `covered` and `triageLine` ask for `VerdictLym` and drop "release yourself" (`internal/dobbyengine/triage.go`, `intake_test.go`, `triageagent_test.go`) → D8 ("triage.go's darn-from-triage checks flipped to lym").
6. The sweep line: `sweepStep`, `sweepCandidates`, `sweepLine`, `TriageState.Swept`, `TriageAgentState.Sweep`, the sweep branches in the hand-on line and in `markTriageListed`, and `NoteView.Title` with its beamcli wiring and test → D8 bundling sweep. It is built in the dobby, not in the module (see F3).
7. Motif drafts: the motif write in `triageAgentWrites`, the triage-agent stencil, and `triageRecipes` in the triage guard with its test → D8 (triage stencil motif drafts). The guard change is forced, since the board would refuse a motif draft without it.
8. `release.go` and `release_test.go`, the `Board`/`Beam` deps, `moduleBoard`, the `refusedReleases` map and the release step in `Tick` → D8 release, D5 clause.
9. `held.go`, `arbiterstop.RoundHeld` and its test, `tendercli.HoldRun`, the `Hold`/`Slack`/`HeldRound` deps and their beamcli wiring, `relayRecord.Held`, the hold in `dispatch` and `held_test.go` → D10. `pruneHeld` is forced by the new `Held` record. The extra handling of a held run's items in `dispatch` traces to none (see F4).
10. `role-autonomy.md`'s Releasing notes section and its held-round lines → the goal's rewording point. `role-triage.md`, `role-cold-agents.md`, `overview.md`'s prose and the `doc.go` files of `autonomyengine`, `arbiterstop`, `tendercli` and `dobbyengine` are forced by the same behaviour changes.

**Goal points → changes**
- D6 (dropped): nothing built, as the goal asks. There is no `ruling-note-prune` row, no prune list and no `clearDoneRuns` change.
- D7: change 3 builds it, through row `tidy-remove-note` in change 1.
- D8 row flips and texts: change 1. `triage.go` checks: change 5. Sweep line with its skip list: change 6, short one skip item (F2). Triage stencil motif drafts: change 7. Release with mechanical `depends_on` and the project rule: change 8, short the bundled-fixes exception (F1).
- D9: change 4.
- D10: change 9, with row `held-round-hold` in change 1.
- D5 clause: change 8 (`release` reads each task again; `dropRelease`).
- Rewording `role-autonomy.md`: change 10.

**Findings**

- F1 — MEDIUM, decision — `internal/autonomyengine/release.go:501-503` (`planReleases`, the `onItsOwn` condition). D8 asks the release to apply "the pass's project rule". That rule, deleted in diff 001 at lines 91-92, also released on its own a task in "the project the hub's board rules name for bundled fixes". The diff drops that exception, so a bundled-fixes task now waits until every draft member of that project qualifies, and is then released with all of them. The summary admits the drop ("does not single it out") with no recorded parent call. No structured config names that project, so the fixer cannot build it alone. Fix: leave the code in place and defer to the run's parent to rule on the dropped exception, or to file it as a board note.
- F2 — LOW, scope — `internal/dobbyengine/triage.go` (`sweepCandidates`) and `contracts/stencils/beam/beam-template-triage-agent.md:117`. D8's skip list includes "a note whose work needs a project or profile `wide`". The sweep does not skip such a note. The agent's stencil makes it escalate instead ("or it needs a project, profile `wide`…"), so one such note hands the whole sweep line on to the orch rather than being left out. Fix: in the triage-agent stencil, on a sweep line, have the agent leave out (`waits`) a note that needs a project or profile `wide` rather than escalating.
- F3 — LOW, scope — `internal/dobbyengine/triage.go:259` (`sweepStep`) against the goal's "the module's bundling sweep line" and its Export "the triage agent's sweep line (sent by the module, in this part)". The dobby's triage step sends the sweep line, not the autonomy module, and no `Pattern-Departure:` trailer or recorded call covers the move. The summary's reason is that the module cannot start an agent. Behaviour matches D8, so this is a placement departure only. Fix: none to the code; defer the placement to the parent's ruling.
- F4 — LOW, scope — `internal/autonomyengine/module.go:132-163` (`dispatch`). Two things trace to no goal point. When a run is held, its agent's question is settled unanswered (`SettleUnanswered`) rather than forwarded. Every item of that run is also downgraded to the info frame. D10 only says that a hold draws no notice to the orch. Settling an agent's open question in creel is a new effect on runs that no decision licenses. Fix: drop the `SettleUnanswered` branch and let a held run's question forward as before, or have the parent record the call.

No tool calls made; no throwaway repositories created.
