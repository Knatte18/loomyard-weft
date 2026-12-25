---
round: 1
focus:
  - "internal/boardengine/noteproject.go placeRunNotes sets Project on store.tasks after the write's fn has returned. Settle whether every check and derived effect a project membership gets through a normal upsert (store validation, save-time invariants, siblings and report computation, events, the returned Task in UpsertResult and MergeTasks, the sync conflict replay) also holds for a note placed this way."
  - "Which write paths can add a note from a run agent's session: trace every caller of writeReporting and boardCriticalSection (internal/boardengine/board.go, front.go, siblings.go) and any lym code that files a note on a run's behalf, such as the arbiter's follow-up work. Settle whether each that the decision record covers gets the run's project."
  - "noteproject.go namesProject and the loaded/store comparison are keyed on the payload slug and the stored slug. Settle whether a payload that names an empty, null or explicit project is honoured when the stored slug differs from the payload's (derived or normalised slug, merge, batch with repeated or missing slugs)."
  - "openProjectOfRun also leaves the note in the root when the project is held by a run, a case the decision record does not list beside done or gone. Settle whether that follows from an existing membership rule or departs from the record, and whether the case of a run on a beam's own entry still gets the beam's project while that run is live."
  - "The decision record asks to state the rule once where agents are told to file notes and have the sampler text follow it. Set loom-fragment-run-limits.md against contracts/specs/loom-run-calls-spec.md and the other texts that tell a run's agent to file a note (darn-fragment-report.md, loom-template-arbiter.md, the beam and autonomy stencils). Settle whether the rule reaches each audience, is true for each reader of the fragment, and is not restated or contradicted elsewhere."
  - "The notice text built in noteproject.go gives a follow-up command. Settle whether a run agent can run it as printed for both ways it offers (another project, or an empty one), and whether it moves the note as the text says."
  - "internal/boardengine/taskguard_test.go and internal/boardcli/verbs_test.go were reshaped (batched seeding, the closed-project write made only for rows that check projects, the other-hub and orch rows now using home-task). Settle whether each row still checks what its name says and which of the record's cases (no project, project gone, held project, run on a beam, merge) no test covers."
---

The seed pass read the decision record and the diff only to choose where round 1 should look.
The run has no plan, so the decision record is the whole answer key.
