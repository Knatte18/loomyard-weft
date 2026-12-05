---
round: 1
focus:
  - "internal/dobbyengine/reportflush.go: does the flush advance the mark and count ids as reported only after the creel post succeeded, and retry a failed post on the next tick?"
  - "internal/dobbyengine/reportflush.go: is the flush scoped to events of runs whose parent beam is this dobby's beam, falling back to the event's beam field when the slug is missing, and does it list each batched event exactly once within the retention window, including lines merged by replay?"
  - "internal/dobbyengine/landnotice.go: is the owed line cleared only after the landing event's append succeeded, and does a failed append post the notice at once without failing the dobby?"
  - "internal/dobbyengine/landnotice.go and config.go: is beam.orch_wake_batched read from the parent beam worktree's beam.yaml, never the task worktree, and is the wake-or-batch choice made through stopclass.Decide with no level comparison outside internal/stopclass?"
  - "internal/dobbyengine/events.go, runnotice.go, severe.go and internal/beamcli/dobbyevents.go: does every dobby event of the five classes carry class, beam and delivery, with the hand-back halt event and run notices included, and is a halted landing tagged hand-back rather than landing?"
  - "internal/beamsetting and the configengine check: are beam.orch_wake_batched (batchable classes only, hand-back and chase refused, default landing and lym-settle) and beam.report_batch_min (default 60, at least 1) validated and named through the key-name helper, and does the set-triage-keys row text cover them?"
  - "internal/stopclass/actions.go: do the orch-wake, arbiter-ruling, hard-cap-extend and landing-rerun rows answer as D2's table gives per level, and do the orch's autonomy text and the overview's autonomy block render them?"
  - "internal/hubevents: are Class, Beam and Delivery optional on Event and Draft so older lines read as before, and are the class and delivery constants as the decision record names them?"
  - "Docs: do docs/overview.md and internal/dobbyengine/doc.go describe the report flush and its keys, without naming the authoring tooling?"
  - "Tests: does reportflush_test.go cover the acceptance scenario of D1 (default keys at full, empty key, halts, replay of an earlier-stamped line, other beam's run, failed post, run_settings full under a halts dobby), and does any added test duplicate existing coverage or assert static prose?"
---

Seed focus for round 1, drawn from the decision record's D1 and D2 and its acceptance criteria.
The cold-agent decisions in the added entries (piecer, arbiter, digest, knock-off) are outside the Takes line and are not part of this diff.
