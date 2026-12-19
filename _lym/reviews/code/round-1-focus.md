---
round: 1
focus:
  - "Reach of the new default in internal/dobbyengine/template.yaml: the record's Scope says a landing with land_notice on wakes the orch at once in every hub. Settle whether a hub whose beam.yaml was already written from the old template, or carries its value from a config reconcile, sync or reinterpretation step, still resolves orch_wake_batched to a list holding landing."
  - "Delivery path, not only the config value: trace a landing notice from landnotice.go through the batching decision in reportflush.go with the key unset, and settle whether any other condition (autonomy level, piecer, event class, which worktree's beam.yaml is read) can still hold it for the [dobby report]. Check whether any test fails if the shipped default lists landing again, beyond the config_test.go row that pins the string."
  - "The reworded haltsChangesLine in internal/dobbyengine/autonomyfold.go: settle whether the notice still states correctly what a hub at halts with no key set gets, including for landings, who is shown it and when, and whether a test or other text still depends on the old wording."
  - "Wording agreement across the template.yaml key comments, contracts/orchrole/orch-role.md and docs/overview.md: settle whether each names the right worktree (the run's parent, the task's parent, the orch's own) and whether 'on wakes the orch' holds for every line land_notice governs, including runs that end without landing, motif Sketch lines and empty landings. Also check other places that describe the landing notice or the batched report (doc.go, reportflush.go comments, pattern/, plugins/ly/skills/) for a stale statement of the default."
---

The diff is small: one default value, its key comments, the role text, the overview, one notice string and one test row.
The open questions are whether the default change reaches existing hubs and whether delivery follows from it.
