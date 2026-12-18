---
round: 2
focus:
  - "internal/orchcli/watch.go (the watcher's binary check), internal/orchengine/watchloop.go (Watcher.Run and restartSafe) and internal/orchcli/dobbywatch.go (the dobby check's start and stop): can a watcher re-exec or exit interrupt a BeamUpWorktree in flight, does any serialization between them deadlock or stall the watcher loop, and what becomes of the check's in-memory state (owed lines, started, goneAgainTold) across a re-exec?"
  - "internal/orchengine/dobbywatch.go (dobbyCheck.read) and dobbyStartError: when the dobby becomes live between the check's second not-live read and its start, what is the orch told, and do the tests cover that case?"
  - "internal/dobbyengine/loop.go (daemon.tick re-seeding a lost state record, and logPreviousEnd): does every path that writes the state record keep the fields the next fresh dobby needs to log an OOM kill, the cgroup among them?"
---

The entries cover the dobby check's interaction with the watcher process, its report to the orch and the state record it depends on.
