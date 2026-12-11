```yaml
lens: fix-code-correctness
outcome: reported
```

Lens: fix-code-correctness. I checked whether the code this fix changed still behaves correctly.

no findings

- The fix changes no code that runs. F2 rewrites only the comment at `internal/orchengine/watcher.go:360`, and F1 changes only two outcome lines in `docs/research`. No signature, branch or caller changed, and the fix adds no test.
- I checked the new comment against each path where `restartOnTurnEnd` returns `restarted=true`:
  - **Failed restart** (`restart.go:87-88`): it saves inside the restart and ends the watcher. Nothing is saved after the restart, and the cursor stays.
  - **Followed restart** (`restart.go:94-95`): it rebinds to the new strand and returns before the save at `watcher.go:371` and before `w.cursor = next` at `watcher.go:375`. The cursor stays.
  - **Dropped restart** (`restart.go:90-92`): it returns before the save and the cursor assignment, so "the cursor stays and nothing is saved after it" holds. It neither rebinds nor ends the watcher within this tick, though. The review's holistic section says the next tick's presence check ends the watcher, so "rebinds … or ends the watcher" is still right as a summary of the outcome.
- The research test run through the gate (20 passed) covers the F1 outcome lines.

I created no throwaway repositories and made no further tool calls.
