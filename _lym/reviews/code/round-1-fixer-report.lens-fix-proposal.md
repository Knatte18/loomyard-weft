```yaml
lens: fix-proposal
outcome: reported
```

Task: the fix-proposal lens, challenging the review proposals the fixer carried out (F2 to F6, and F1 where it touches them).

1. **MEDIUM**: the at-question holder pass in `judgeRunLockHolder` (`internal/pairteardown/skip.go`, `stopped := paused || (!parentLocked && t.atQuestion(slug))`) is not gated by `Request.QuietAtQuestion`.
   - Every skip path now ends an unpaused holder whose agent waits for an answer, at once. These include an `EntryEnded` or `EntryOwnedElsewhere` verdict, including the `Local` request in `originseams.go`, a done board entry, a Finalize Done, and `lym reed down`. Before, the holder was waited for and then refused.
   - This contradicts the new field doc in `teardown.go`: "Set it only for a removal the operator asks for, since it ends a run that waits for an answer." It also contradicts the new summary line: "Only `fabric remove` asks for this".
   - No test covers a skip path with the flag unset and an at-question holder.

2. **LOW**: the F3 sentence proposed by the review, "Such a holder is passed at once, with no wait, and the owned-process end then ends it" (`skip.go`, `awaitRunLockOrPass` doc), claims more than the code holds.
   - A paused or at-question pass applies to an unknown holder too (`runLockHolderPasses`). A holder missing from the owner record, such as a hand-run step, is not ended by `endOwned`.
   - `EndSession` then waits in `awaitRunLock` and refuses. The `endOwnedBeforeSession` doc already names processes "the owner record could not reach".
   - The file header says "the owned-process end and the loop end reach it", which this sentence narrows to the owned-process end.

3. **LOW**: the F6 rewrite proposed by the review (`internal/fabricengine/remove.go`, `RemoveDiscardingTaskBranch` doc) drops what "as Remove does" carried.
   - The comment now never says that the remote steps are handed to a detached child, or what `force` and `rerun` do.
   - "Its remote steps" and "so the caller waits on neither" then have no stated basis, and a reader cannot tell what the call refuses or when it returns.

F2, F4 and F5 as proposed: I built no breaking case beyond item 1. `archive_tags` has no other doc in `battencli` that the F5 change leaves stale.

Tool calls:
- `grep` for `archive_tags` and "archive tags" in `internal/battencli`: my context did not show whether the CLI output documents the field elsewhere.

No throwaway repositories were created.
