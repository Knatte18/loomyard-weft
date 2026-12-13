---
round: 1
focus:
  - "Run states that release a note: the record's Idea says a run's note waits until the run lands, stops or is cancelled. Settle what `filingRunInFlight` (internal/beamcli/dobbytriage.go) with `boardengine.IsRunStatus` answers for each way a run ends or stops (landed, cancelled, stopped, halted, failed, done, relaunched), and whether that and the docs' wording about halted runs match the record."
  - "Quiet-period arithmetic in `triageLineGoes` and `postTriage` (internal/dobbyengine/triage.go): settle whether judging quiet only over fresh `batch` notes that do not wait for a run matches 'no covered note has been filed for a quiet period'. Consider already-listed, held and waiting notes, notes of differing per-task QuietMin, BatchCount and BatchMin, and when the notes a run releases go."
  - "Effect of dropping a waiting note from `listed`: walk the rest of the tick (posted and held memory, due lines, owed intake lines, the full-autonomy sweep and any other reader of covered notes) and settle whether each behaves right for a note that is absent for a while and then appears, including one already listed whose filing run takes a run status again."
  - "Who gets `filed_by`: settle whether `IsRunAgentSession` plus `agentname.TaskSlug` selects exactly the sessions the record means by a run (check beam dobby, triage agent, answerer, driver, sandbox-hub and other-hub session names), and whether a slug from another board could match an unrelated task here."
  - "Life of `filed_by` across board writes: check every path that adds, renames, merges, promotes, imports or replays an entry (internal/boardengine, including replay.go and the store's upsert and merge paths) against the field's doc comment that only the adding write stamps it and no write changes it, and whether a test covers the replay claim."
  - "The `beam.triage_batch_min` change from wait to cap, with its default 60 to 240, and the new `beam.triage_quiet_min`: check existing configs and run_settings that set the old key, config reconcile of the new one, and every remaining place that states the old meaning, default or key list (grep the whole tree, including orch role contracts, help text and the settlement table)."
---
Seed focus only; no round has been judged.
The decision record holds a Goal section and no rulings, so the Idea bullets there are the answer key.
