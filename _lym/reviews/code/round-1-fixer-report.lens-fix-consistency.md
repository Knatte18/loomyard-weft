```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of the fix's change set against its surroundings.

1. **MEDIUM**: `internal/fabricengine/executor.go` `outcomeClassOf` (new `OutcomeRefused` case). The module doc that enumerates this mapping was not updated.
   - `internal/fabricengine/doc.go`, the "The engine's one rule of its own is `outcomeClassOf`" paragraph, lists the named failures ("anchor stop, auth refused, takeover, … transport failure or origin ahead").
   - It then says "A retry left to the next push is deferred, and any other error is failed."
   - A `*fabriccore.Refusal` is now classed `refused`, ahead of every other class, so the paragraph is false.

2. **LOW**: same change. Its twin table `TestOutcomeClassOf` (`internal/fabricengine/executor_test.go`) got no refusal row.
   - The table has a row for each class the mapping returns, including the precedence rows (`TakeoverAheadOfRejected`, `ExhaustedAheadOfTransport`), and has nothing for `OutcomeRefused`.
   - Only the shed-module test now holds the engine's mapping. F3 added the core push-rule row but not this one.

I found no other disagreement in the pull lock and warning changes, the `ranAmong` fold, the pattern edit or the commit message's named holding rows.

Tool calls:
- Bash grep over both `doc.go` files and for `outcomeClassOf` users: my context did not hold the doc paragraphs or `executor_test.go`.
- Bash read of `TestOutcomeClassOf`, the relevant `doc.go` paragraphs and the lock and warning lines of `pull.go`: the grep gave only line numbers for them.
