---
round: 1
focus:
  - "internal/loomrecipe/firstsession.go: does the walk route rows as a real run does (block gate, entry gate, skip_to, on_done) for each embedded recipe a board entry can run, and does the partly filled shedrecipe.Env serve every gate the walk can meet without an error or a nil call?"
  - "Block rows and the discussed flag: does passing every gate-holding block row to its on_done, and answering SeedDiscussedRecord from task.Discussed, match what the engine does for discussed and undiscussed entries?"
  - "internal/shedrecipe/sessionrows.go: for each engine in StartsWithoutSession and SessionModelKey, read the producer and settle whether its row launches no session, or exactly one session on the named setting, at a run's start; this includes AheadCheck, DriftAwait, DependencyAwait, DiscussionWrite and the engines left out of both tables."
  - "internal/battencli/accountpick.go firstSessionKindAndModel: do the kind and model on the reservation equal what the launching session later records (kind name, resolved model form, empty-setting default, driver or model-spec overrides, config layers read from prime)?"
  - "AdmitTaskStart's new failure paths (board open, missing entry, unreadable setting, recipe parse, model-spec or registry error): which of them can now refuse or error a task start that succeeded before, how does dobby handle that error, and is that behaviour licensed by the board entry?"
  - "The board entry's Idea offers two alternatives and asks for the status-line wording amendment: does any doc, package doc or comment in the repository still say the first status line call removes the reservation, or still describe a reservation with no kind and model in a way the diff makes wrong?"
  - "The seam allowlist additions in internal/loomrecipe and internal/shedrecipe: do the Loosened-Check trailers name each widened check with a measured cause, and do the new imports keep the repository's dependency rules in PATTERN.md and the docs it names?"
  - "The change description and docs/reference/claude-accounts.md: check each claim against the code (the engine lists, when no kind or model is reserved, the test coverage claimed, the Merge danger door and blast radius)."
  - "TestFirstSessionOf and TestAdmitTaskStart_ReservesTheFirstSessionsKindAndModel: do they take expected values from an independent source, and is any behaviour that guards run or ledger state left uncovered or covered twice?"
---

Seed focus for round 1.
The board entry asks for a reader that resolves a recipe's first row's kind and model before launch, or a design change instead;
the diff takes the reader route, so most of the risk is in how closely that pre-run reader agrees with a real run.
