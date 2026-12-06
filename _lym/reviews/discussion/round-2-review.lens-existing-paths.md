```yaml
lens: existing-paths
outcome: reported
```

Existing-paths lens: I traced every existing code path that writes, resets or reads the state each decision introduces or changes.

**Paths traced, per decision**

- D1, Orch seam and `RunNotices.Post` handing lines in process: the knock-off's `chaseStall` reads `ErrNoOrchStrand` (`knockoff.go:605`) and the piecer's hand-on reads it too (`piecer.go:586-591`). Survives, since D1 keeps the error contract.
- D1, `StampAutonomy` stamps on dobby lines (`beamcli/dobbytriage.go:40`, `dobbyintake.go:49`, `dobbydeps.go:161`): D4 strips the stamp from the quote. Survives.
- D3, `isOpenQuestion` widened to questions a program holds:
  - `AwaitsReply`'s asked branch and its answered branch (`verbs.go:1064-1066`, relayed reply with `ReplyTo` set to the original): survives.
  - `OpenQuestions` → dobby `Questions` seam → `readQuestionStalls`: survives.
  - `sweepSubjects` and `releaseGoneHolder` settling a gone asker's questions (`sweep.go:211-212`, `235`): survives.
- D3, how the original settles, through the knock-off line the dobby builds (`knockoff.go:613-635`): **breaks** (F-A).
- D3, the orchroute rule: it is shared with the decision-add admission and with geometry readers of `Destination` (`loomcli/decision.go:1982-1993`, `battencli/notices.go:51`, `beamcli/dobbydeps.go:616`, `driftcli/amend.go:108`, `boardcli/intakestart.go:141`). **Breaks** unless the rule is scoped (F-B).
- D3, `DropRun` on pair teardown: it drops only unread mail, and the module has read the originals it holds. Survives (D4 settles a torn-down asker's original on reply).
- D3, the new sweep together with existing creel retention of read originals the module already mailed on: unclear (F-C).
- D3, `releaseGoneHolder` on a forward to the orch whose sender is the module program (`sweep.go:242-258`, `waitsForHubOrch`): survives.
- D3, the chase line for an original the module holds tells the orch to `--reply <id>` "when you hold it". Creel's reply needs the holder (`verbs.go:343`), and the line already offers `creel log`. Survives.
- D5, `orch-role.md` pointers to `role-autonomy.md` (`orch-role.md:44-45`, `94`, `135`, `141`, `144`, `203`, `271`): D5 rewrites them. Survives.
- D6, landed read from the run's own status, then `clearDoneRuns` → `battencli.ClearDoneRun` removes the run's records once it is done (`donerun.go:1-30`, `cleanup.go:143-155`). **Breaks** (F-D).
- D8, release against the existing triage-line pass (`beam.triage_wait_h`): survives.
- D10, `lym tender pause --hold` from the module against the knock-off's held-stall memory (`holdKnockOffs`, `knockoff.go:409`): survives.
- D12, drain at `off`: orchroute stops rerouting through `autonomy-route`. Survives.

**Findings**

- **F-A: BLOCKING, design, `_lym/discussion/decision-record.md:126-130` (D3)**
  - A rerouted question whose forward goes unanswered never settles. D3 settles the original only "once the knock-off line for it reaches the module", but that line is not reliably sent to the orch:
    - At `full` with the orch's slack button on, the stall's knock-off goes to Slack alone. `OrchSentAt` is set and `sendOrch` is skipped, so nothing passes the Orch seam (`internal/dobbyengine/knockoff.go:617-627`).
    - At `halts`, the knock-off row is `none` (`internal/stopclass/actions.go:271-274`, read at `knockoff.go:614`), so no knock-off line exists at all.
  - The original stays open, so `AwaitsReply` holds the asker's turn end with no bound.
  - The module marks the original each tick, so the new sweep never moves it either.
  - Fix: settle the original on an event every level produces, such as the creel unanswered settle of its forward (`chase.go`'s `UnansweredNoReply`) or the dobby's chase line. Add that case at `halts` to the tier1 D3/D4 acceptance bullet.
- **F-B: MEDIUM, design, `_lym/discussion/decision-record.md:94-95` (D3)**
  - The reroute is placed as "one rule" inside `internal/orchroute` that `Destination` applies. But `lym loom decision add --by parent` admits its caller through `orchroute.Destination` and `orchcli.NearestLiveParent`, which calls `Destination` (`internal/loomcli/decision.go:1982-1993`).
  - Battens' notice destination, the dobby, drift amend and intake start use it for geometry too (`battencli/notices.go:51`, `beamcli/dobbydeps.go:616`, `driftcli/amend.go:108`, `boardcli/intakestart.go:141`).
  - Applied inside `Destination`, the rule would resolve the admitted parent to the module. The orch would then be refused, against D3's own Bound at line 136.
  - Fix: put the rule in the post-resolving callers only (`creelcli.parentReceiver` and `orchcli.postNotice`), or in a separate orchroute entry those callers use, and state that `Destination` and `NearestLiveParent` keep their answer.
- **F-C: MEDIUM, design, `_lym/discussion/decision-record.md:144-147` (D3)**
  - The module marks "each post it holds that it has neither relayed a reply to nor settled", and the sweep moves every unmarked post, "a post the module has forwarded" included.
  - A notice expects no reply, and creel never settles it. So every notice the module has already mailed stays a candidate.
  - Once the module stops, the sweep re-delivers every such notice to the fallback orch: a burst of duplicates of handled notices.
  - Fix: state that a notice counts as settled once the module has mailed it on, so only questions and unhandled posts are marked and moved.
- **F-D: MEDIUM, design, `_lym/discussion/decision-record.md:233-234` (D6)**
  - "Landed" is read from the run's own status, and "a note whose run's status no longer reads stays". But the dobby's done-run clear removes a done run's status and records within ticks of its landing (`internal/dobbyengine/donerun.go:1-30`, `internal/battencli/cleanup.go:143-155`).
  - So D6 prunes only in the window between landing and the clear. It never prunes a note for a run cleared earlier, including every note the entry saw, or one whose task landed while the level was below `full`.
  - Fix: read "landed" from a record that outlives the clear, such as the tracked landing record or index row, or the dobby's counted landings before the clear. Or prune inside the clear step, then add the cleared-run case to the D6 tier1 acceptance bullet.

**Tool calls**

1. `internal/loomcli/decision.go:1960-2000`, plus callers of `NearestLiveParent` and `NoticeDestination`: the manifest listed `orchroute.Destination`'s caller in `decision.go` but not its use as the decision-add admission.
2. grep for creel's reply holder rule in `internal/creelengine/verbs.go`: the manifest lacked who may reply to a message the module holds.

I created no throwaway repository.
