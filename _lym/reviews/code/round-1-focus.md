---
round: 1
focus:
  - "internal/dobbyengine/runwatch.go, watchRun and postWatchLines: after a drop restores line.Before and clears StatusSeen and ChildSeen, does the next tick owe the same stop again for every kind of line watchRun can owe? Settle it for a nil Before (a first reading), for a dead-driver line whose told reading differs from the remembered one, and for any other memory field watchRun changes along with Last."
  - "internal/dobbyengine/runwatch.go, the len(owed) == 1 condition and the age-based drop beside it: with several lines queued for one run, or a post that fails for some lines and not others, can a stop that still stands be lost, or an already posted line be owed twice?"
  - "internal/dobbyengine/land.go, landBeam: walk the episode through each transition among refused, review wait, parent owned elsewhere and a closed step, including a daemon restart. Settle whether each notice is posted as often as the comments and doc.go say, and whether any other reader of LandState outside this function treats a ParentElsewhere step as closed or as something else."
  - "internal/dobbyengine/loop.go and tidy.go, tidyStep and settleTidy: now that a failure no longer ends the tick, is every error path of the step safe to retry on the next tick, including the deadline path with its no-report line and a failure after a notice already went out? Settle whether any later step of the same tick relied on the tidy step having succeeded."
  - "internal/dobbyengine/doc.go, the comments in land.go, runwatch.go, state.go and loop.go, and the commit messages: does each claim about retry, once-per-episode logging and what a failure holds match what the code does?"
  - "internal/dobbyengine/tidy_test.go, land_test.go and runwatch_test.go: would each changed or added test fail without its fix, and does the rewritten run-watch case still check everything its earlier form checked?"
---

Seed focus for round 1, drawn from the decision record and the diff from 820cdc6ef6a06df4473544d75ceff1e363020ff4.
The run has no plan, so the decision record's goal is the answer key.
The entries name places and open questions only.
