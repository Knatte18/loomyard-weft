```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals carried out for F2, F3 and F4.

no findings

- **F2:** `rowErr` is set the same way `continued` is, inside the `SpawnPass` closure. A later successful pass cannot clear it, because it is written only on error. The red check shows the new assertion failing on a hard error after the spawn.
- **F3:** `os.Getpid()+1` is never the test process's own pid, including when that pid is 1. The comment above it still holds.
- **F4:** only the done arm calls `DriverAlive`, and this child is running. The `./internal/dobbyengine` guard gate passed after the field was removed, so no nil call is reached.

No tool calls and no throwaway repositories.
