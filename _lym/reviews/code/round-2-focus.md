---
round: 2
focus:
  - "internal/dobbyengine/config.go ConfigSpec, the category of beam.hub_max_runs: does it match what PATTERN-config-layers says for a bound of this kind (compare gate.slots in internal/gateslot/config.go), and do the layers the key resolves over match what the key's doc, the template comment and _lym/landing/summary.md claim?"
  - "internal/battencli/dobbyreads.go HubSlots against a dobby's own count (drivePasses in internal/dobbyengine/passes.go, BuildView in internal/dobbyengine/view.go): do both apply one slot rule for every run state, including done runs with and without a held driver lock, and for runs whose seed, parent, status or owner does not read?"
  - "The overshoot bound for beam.hub_max_runs stated in internal/dobbyengine/doc.go and _lym/landing/summary.md: does it hold when several dobbies tick together, each starting several tasks from one hub read, before their status files exist?"
  - "A failed hub read, in startReady (internal/dobbyengine/starts.go, with tick in internal/dobbyengine/loop.go) and in DobbyViewReader.Read (internal/battencli/dobbyreads.go): what else stops or goes unreadable, and is that consistent with the docs of those functions and of the package?"
  - "Test coverage of the hub cap: which of these behaviours has a row that fails when it breaks - one lazy hub read per tick, none with no ready task, a failed read, the starts-resume log line, pawl runs without their landing hold, WaitingTask.Ready() under AtHubMaxRuns, an unread hub cap in readHubSettings, and the board refresh on a write to the key?"
  - "_lym/landing/summary.md, section Merge danger: do the door and blast radius cover what a new beam.yaml key and its default do to an older binary and to an existing hub?"
---

Each entry names a site and a question for a fresh read of the committed diff.
