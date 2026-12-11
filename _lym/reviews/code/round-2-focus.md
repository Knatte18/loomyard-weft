---
round: 2
focus:
  - "In internal/dobbyengine/runwatch.go, postWatchLines drops an owed line both for age (watchLineMaxAge) and after repeated failed posts: for each drop path, including when no orch strand is recorded and Post answers posted false with no error, is a run's standing stop owed again on a later tick, and is any line already posted owed twice?"
  - "Do the postWatchLines doc comment, the run-watch bullet in internal/dobbyengine/doc.go and the design decisions in _lym/landing/summary.md say what the code does for both drop paths?"
  - "In TestRunWatch in internal/dobbyengine/runwatch_test.go, do the rows for dropped lines fail without the behaviour they name, including a stop that follows a running reading, where StatusSeen and ChildSeen must be cleared for the next tick to read the child again?"
---
