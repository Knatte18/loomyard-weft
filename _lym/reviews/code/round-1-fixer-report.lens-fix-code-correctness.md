```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code the fix changed (F2–F4 in `internal/dobbyengine/loop_test.go`, commit 091b666a2).

no findings

Traced:
- **F2 (`rowErr`):** an error from `row.Call` sets `rowErr`, and the new assertion fails after `h.run`. A later successful pass never clears it. The red run failed on this assertion alone.
- **F3 (`os.Getpid()+1`):** `spawnConfirmed` reads it as a foreign pid in every environment, so the row still respawns. The `strconv` import is added.
- **F4 (`DriverAlive` removed):** only the done arm calls it, and this child is running. The guard gate passed with the field nil.

I made no tool calls.
