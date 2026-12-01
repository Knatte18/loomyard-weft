---
round: 2
focus:
  - "internal/dobbyengine: do startReady (starts.go) and BuildView (view.go) read the same plan-ahead start condition for every candidate, including the open front task and a task held by beam.max_runs, the hub cap or an unread hub? Check which tasks each side counts toward the bound."
  - "internal/dobbyengine countsAhead and its callers: which runs count toward the plan-ahead bound, compared with the exemptions slotsTaken applies (an ended entry, a run the state record marks OwnedElsewhere) and with what the decision record asks?"
  - "internal/battencli/dobbyreads.go: trace RunView.AheadMarked from the run's board entry and the unreadablePlanAhead episode through a dependency landing, a task starting and a task leaving the board. Does each behaviour have a test that fails when it breaks, including a judgment that fails to read and so holds the start?"
  - "Tests added or changed for the plan-ahead bound and WritesDiscussion (internal/dobbyengine/view_test.go and starts_test.go, internal/shedbuild/planahead_test.go): would each fail if the behaviour its name states were removed?"
  - "Text that describes the behaviour: do the `lym beam status` help in internal/beamcli/cli.go, the doc comments on startReady and BuildView, and _lym/landing/summary.md match what the code does?"
  - "internal/shedrecipe/entries_bouncer.go and other production Go: is every config key name that has a named constant referenced through it rather than repeated as a literal?"
---
