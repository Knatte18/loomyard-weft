---
round: 1
entries:
  - key: runs-hub-registrations-not-package-level
    status: closed
    finding: F1
    reason: "5655044b7 builds runsHubRegistrations at package initialisation from runsHubStartStates, which covers every newRunsFixture and newQueueHub start state; runsHubRegistration(tb, ...) only looks up and fails naming the list, and the mutex is gone"
---
