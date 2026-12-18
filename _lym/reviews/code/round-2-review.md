---
verdict: APPROVED
findings:
  - id: F9
    carries: F2
    severity: MEDIUM
    class: design
    location: internal/beamcli/dobbyautonomy.go#dobbyAutonomyModule
    summary: While the module runs, triage, sweep and triage-conclusion lines are still mailed to the nearest live orch up the beam chain (Deps.Orch is nearestLiveOrch, and mailOutcome in internal/autonomyengine/handover.go uses it for every kind), against the arbiter's ruling on F2, and no test pins own-orch routing.
    fix: "The arbiter ruled on F2 (2026-12-18): \"Option (a). While the module runs, it mails triage, sweep and triage-conclusion lines only to the worktree's own orch. Add a Deps seam to internal/autonomyengine, such as LineOrch func() (string, bool), use it in mailOutcome for those kinds, and wire it in dobbyAutonomyModule to ownLiveOrchStrand(worktree). A mail that fails because that orch is not live keeps the notes fresh (D7). Release offers, intake and tidy mail keep the nearest live orch. docs/overview.md:1168 and internal/beamcli/doc.go:39 stay as they are, and a test pins the own-orch routing.\" None of that is in the code yet. (1) In internal/autonomyengine/module.go, add to Deps a field `LineOrch func() (strand string, recorded bool)`, documented as resolving the dobby's own worktree's live orch, which triage, sweep and triage-conclusion lines are mailed to. (2) In internal/autonomyengine/handover.go, make mailOutcome resolve the receiver with m.deps.LineOrch when it.kind == triageKind, and with m.deps.Orch otherwise. Keep the existing OutcomeNotSent with errNoOrch when the resolver reports false. handTriage and the LineTriageConclusion branch of Hand already go through mailOutcome with triageKind, while handTidy and handIntakeConclusion use tidyKind and intakeKind, so they keep the nearest orch. mailWaiting and offerDrafts call m.deps.Orch directly and stay as they are. (3) In internal/beamcli/dobbyautonomy.go, set `LineOrch: ownLiveOrchStrand(worktree)` in the Deps literal. ownLiveOrchStrand is in package beamcli, internal/beamcli/dobbyrelay.go:220, and returns func() (string, bool). Change the function's doc line \"It mails the nearest live orch up the beam chain from worktree\" to say it mails triage lines to the worktree's own live orch and every other line to the nearest live orch up the beam chain. (4) In internal/autonomyengine/handover_test.go, give Deps a LineOrch returning a strand distinct from orchStrand, such as \"ly:own:orch\". Have the Mail stand-in record each receiver beside its line, and assert that the triage mails (the operator-put refused line, the operator-cell line and the hand-on) went to that strand while the intake, draft-offer and tidy mails went to orchStrand. The dobby already keeps a line's notes fresh on OutcomeNotSent (postTriage in internal/dobbyengine/triage.go), so no dobby change is needed. (5) In _lym/landing/summary.md under \"Behaviour to know about\", replace the line \"The module mails the nearest live orch up the beam chain, where a triage line through the relay went to the worktree's own orch alone.\" with one saying the module mails triage, sweep and triage-conclusion lines to the worktree's own orch, as the relay did, and its intake, tidy and draft-offer mail to the nearest live orch up the beam chain. Unverified: that the new assertions fail once mailOutcome uses m.deps.Orch for every kind again."
prior:
  - id: F1
    status: resolved
    answer: moduleTick in internal/dobbyengine/module.go now reads the intake record and gives the module no IntakeInterval while one stands, and TestModuleTick's row AProbeTickWhileAnIntakeRecordStandsGivesNone pins it.
  - id: F2
    status: open
    answer: "Ruled in scope, and the arbiter's ruling picks option (a). The code does none of it: dobbyAutonomyModule still sets only Orch to nearestLiveOrch(worktree), mailOutcome uses it for every kind, and grep finds no LineOrch. Carried as F9 with class design."
  - id: F3
    status: resolved
    answer: "Line.OperatorText exists. postTriage sets it to triageLine(false, ...), and handTriage quotes it on a worktree-level refusal under the operator verdict. The flow test pins the header `kind: triage; verdict: operator` with the proposal quote and the board-and-slack reach, and TestTriageAgent pins the OperatorText wording."
  - id: F4
    status: resolved
    answer: contracts/orchrole/role-intake.md now names the run relay's [dobby intake] line and, at full, the module's [autonomy] mail, with the timer's waiting-issue listing.
  - id: F5
    status: resolved
    answer: internal/beamcli/doc.go now says the triage seams conclude the agent and the autonomy module starts it under <shortname>:AUTONOMY.
  - id: F6
    status: resolved
    answer: intakeStart prints waiting and left_out with a refusal after the listing (startRefused). runIntake mails the waiting issues on !listing.OK, and the flow test's startFails tick pins the #7 mail.
  - id: F7
    status: resolved
    answer: tidyMemory carries Mailed, handTidy answers mailed with no second mail for a mailed report, and forgetMailedTidies drops a mailed entry once its file is gone. The flow test hands the same report twice and counts one tidy mail.
  - id: F8
    status: resolved
    answer: The header comment of beam-template-intake.md now names `lym board intake start` as the starter, run by the orch or the autonomy module's intake timer.
---

### [MEDIUM] Triage lines still go to the nearest live orch, against the ruling on F2

**Location:** internal/beamcli/dobbyautonomy.go#dobbyAutonomyModule

**Issue:** The arbiter's 2026-12-18 ruling on F2 chose option (a):
while the module runs, triage, sweep and triage-conclusion lines go only to the worktree's own orch, through a new `LineOrch` seam wired to `ownLiveOrchStrand(worktree)`, and a test pins that routing.
The tree at HEAD has none of this.
`dobbyAutonomyModule` sets only `Orch: nearestLiveOrch(worktree, sender)`,
and `mailOutcome` in `internal/autonomyengine/handover.go` resolves every kind's receiver through `m.deps.Orch`.
`grep` finds no `LineOrch` in `internal/`.
So `docs/overview.md:1168` ("A line never walks up to an ancestor orch") and `internal/beamcli/doc.go:39` are still false for the module's path,
and the change description's "Behaviour to know about" still states the nearest-orch routing the ruling rejected.
The parent ruled the finding in scope, so it is carried as fixer work under class `design`.

## Notes on the focus directives

- `moduleTick`, `runIntake` and `intakeagent.Start`: a timed start can no longer replace an unconcluded record.
  `moduleTick` leaves `IntakeInterval` zero whenever `intakeagent.ReadRecord` finds a record, whatever the state of its strand, or fails to read one,
  and `runIntake` does nothing at a zero interval.
  `TestModuleTick`'s row `AProbeTickWhileAnIntakeRecordStandsGivesNone` pins this.
  The guard turns on whether the record exists, not on whether its strand lives, so an ended strand is covered.
- `dobbyAutonomyModule`: every module mail, triage lines included, goes to the nearest live orch.
  The ruling asks for the worktree's own orch for triage, sweep and triage-conclusion lines,
  and `docs/overview.md:1168` and `internal/beamcli/doc.go:39` state that rule, so the code is the outlier (F9 above).
- `handTriage` and `postTriage`: on a worktree-level refusal the mail carries the operator verdict, the board-and-slack reach at full,
  and the line's `OperatorText`, which is the proposal wording with no release ask, followed by the refusal.
  `handover_test.go` pins the header, the quote and the reach.
  `triageagent_test.go` pins the `OperatorText` wording.
  The earlier `proposes` assertion moved onto `OperatorText` and the module's mail, so it was not loosened.
  The `seen` change for a start that left out every note follows D7, which keeps those notes fresh.
- `role-intake.md`, `beamcli/doc.go` and the intake stencil's header now agree.
  The verb starts the intake and triage agents, run by the module at `full` (and by the orch for intake).
  Reports reach the orch as the run relay's line, or at `full` as the module's `[autonomy]` mail.
- `runIntake` with `intakestart.go`: a start that fails after the listing prints `waiting` and `left_out` with its error,
  and `runIntake` mails the orch the waiting issues before it returns the error, so the orch still hears of them.
- `handTidy`: a report handed again after its mail went out is answered `mailed`, and nothing is mailed again.
  D8 says the memory goes once the mail is out.
  The code keeps a `Mailed` marker until the report file is gone, which round 1's F7 fix asked for so that a re-hand cannot mail a wrong report.
  Nothing in the tree deletes board-tidy reports under `TidyDir`, so in practice these markers are never dropped and the cache keeps one small entry per tidy.
  That is below the bar for a new finding in this incremental round.
- Related to the last point, outside the bar for an incremental round:
  a start that fails after a listing makes `runIntake` return `false` for `OwesTriageLine`.
  The removed `listIntake` owed the line in that case,
  and D8's "a listing that started no agent owes triage its line" reads as including it.
