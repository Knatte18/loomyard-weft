---
round: 2
focus:
  - "The config meaning change of beam.triage_batch_min, from a wait before a batch lists a note to the most a note waits, the wait for its run included: look at the beam module's Reinterpretations in internal/configreg/configreg.go, any rewrite function in internal/dobbyengine, and _lym/landing/summary.md, and settle whether a value a hub already set is rewritten or flagged as PATTERN-config-layers asks, in the Bolt file, worktree files and board run_settings, and whether the change description agrees with the code."
  - "Release of a run's follow-up notes: look at filingRunInFlight in internal/beamcli/dobbytriage.go, the writers of the board's run status, and the wording in docs/overview.md, internal/dobbyengine/doc.go, README.md, contracts/orchrole/role-triage.md, internal/beamsetting/beamsetting.go and internal/dobbyengine/template.yaml, and settle which run states (landed, halted, paused, cancelled, running) release or hold a note and whether code, docs and the board entry's Idea agree."
  - "Every reader of triage notes that can list or take a note, including postTriage and sweepCandidates in internal/dobbyengine/triage.go: settle whether each treats a note still waiting for its filing run the same way."
  - "The filed_by field's lifetime: look at stampFiledBy in internal/boardengine/taskguard.go and renameSlug in internal/boardengine/rename.go, and settle whether the stored slug always names the task of this board whose run filed the note, for a run of another hub that owns this board as a sandbox and across a rename."
---

The focus covers the sites the fixes are expected to touch.
