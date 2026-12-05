```yaml
lens: fix-way-forward
outcome: reported
```

Task: check that every refusal, way forward, row and test the round-3 fix introduced can be reached and carried out, and that each leads to progress.

no findings

- D5's new refusal of a created task left with a status other than `draft` says to leave the status unset, and doing so works. `applyDraftRule` (`internal/boardengine/draft.go:34-45`) drafts a task that was loaded as a note when its status is null or `""`, because the triage write passes no released slug. The guard runs after that rule, so the second write passes and reads `draft`. `stampReleases` does not stamp a draft task, since `Queued` is false for it.
- D4's agent writes name no status, so the agent never meets that refusal in normal use. If it did, D4's escalate clause ("a write it needs is refused") hands the line to the orch, so the line is not lost.
- The new acceptance row ("a release of a task the write made (a status other than `draft`)") and the two rewritten pass rows can be built with a stand-in board. They cover only states that `ApplyPatch` and `applyDraftRule` can produce.

Tool calls made: none; my context already held every file this lens needed.
