```yaml
lens: fix-code-correctness
outcome: reported
```

Task: correctness check of the fixer's code changes for F1, F2, F3 and F9.

no findings

- **F1:** Nothing outside the removed method called `RelaunchUnderAccount`. The helpers it used (`FindRun`, `reconstruct`, `reseedAfterRelaunch`) keep other production callers, and the audit table row and its comment bullet went with it.
- **F2:** `StartLimit` has no remaining reference, and `timeLimit` keeps its callers.
- **F3:** `before := env.rec.Len()` still precedes `Pull`. A skip or error returns the same `HubSidePull` fields as before, and `Grew` now matches its stated contract ("the pull recorded a mutation") and the pair-pull sibling. `Bolt.runPull` passes `rec` into the run env.
- **F9:** The change is to a comment only.
- **Tests:** The fix added none.

Tool calls:
1. `git grep` for the removed symbols and their helpers' callers, plus `Bolt.Pull`: my context lacked the caller sites and the body of `Pull`.
2. `git grep` and `git log` for `runPull`, `Grew` and `headMoved`: my context lacked the recording path and the contract of `Grew`.
