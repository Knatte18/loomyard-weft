```yaml
lens: fix-consistency
outcome: reported
```

Task: a fix-consistency check of the round-4 change set against the decision record's sibling text.

1. **MEDIUM.** D10's new paragraph says "Only the action runners that follow HEAD, `runMergeStart`, `runMergeConclude` and `runMergeReset`, get plumbing-and-confined forms". The bullet list right under it still has "`merge-stage` stages as D7's stage does". That is a confined index write through D7's private index copy, not the in-process runner. The runner `MergeStageResolvedRule` emits is `runStageResolved` (`internal/fabricengine/merge.go:501`), and it runs `repo.StageResolved` (git add) in the worktree. So the "only" sentence and its own bullet list disagree on which runners change. Either add the stage runner's code side to the sentence, or say that the stage runner's code side takes D7's stage form.

2. **LOW.** In D10's `webster-reset` paragraph, the new sentences went in between "and resets the index and the worktree to it." and "That target comes from files the tent writes:". The sentence just before "That target" now ends "so the run uses a form that names the own branch". "That target" no longer reads as the batch report's `head_sha`. Move the inserted sentences after the target paragraph, or name "the report head" explicitly.

3. **LOW.** D9 now gives the prime its own refusal: it says the git dir is the common dir and names a host shell or `shuttle.tenting` off. The D9 acceptance criterion is unchanged: "refuses a tent that can write the code store's `refs` … with the message naming `_tenter/` and `lym tenter approve`". It has no row for the prime refusal's different message. That leaves the twin of the D9 change stale.

No throwaway repositories created.

Tool calls:
- Grepped `pattern/*.md` for orch/prime, to check whether the hub orch runs in the prime against D10's tented-orch text. My context lacked where the orch runs. Result: the prime orch exists, and beam orchs run in linked worktrees, so no finding was raised.
