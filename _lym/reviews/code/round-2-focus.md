---
round: 2
focus:
  - "internal/battencli/accountpick.go, AdmitTaskStart and firstSessionKindAndModel: can any failure to read the board entry, recipe, config, gate setting or model-spec refuse or hold a task start, and do the AdmitTaskStart doc comment and docs/reference/claude-accounts.md describe what happens on such a failure?"
  - "internal/battencli/accountpick.go, firstSessionKindAndModel against Seed-Child's settings preparation (prepareRunSettings in internal/battencli/runsettings.go and its wiring in internal/battencli/wire.go): does the reserved model, and the routing past gated rows, follow the task's run profile, the recipe's default profile and the board entry's run_settings as the run itself will read them?"
  - "internal/shedrecipe/sessionrows.go, sessionlessStartEngines and StartsWithoutSession, with loomrecipe.FirstSessionOf: for a jacquard run whose board entry depends on an unlanded entry and is planned ahead, does the reservation name the session that launches first, and is a jacquard run with no dependency still reserved for its first writer?"
  - "internal/battencli/accountpick.go, firstSessionKindAndModel: in each of these cases, does the reserved kind and model match what the first launch records, or stay empty: an empty or non-string model-spec setting, a writer model-spec resolving to a non-Claude engine, an entry flagged discussed with no stored decision record, and a run whose driver kind is llm?"
---

Each entry covers behaviour of the first-session reader or its session table that a fix in this round may have rewritten.
