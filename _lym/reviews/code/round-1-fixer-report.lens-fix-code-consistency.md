```yaml
lens: fix-code-consistency
outcome: reported
```

Task: fix-code-consistency check of the F1/F4 change set.

**Unchecked sets:** none. I searched for siblings of both F1 (lock-wait readers, refusal text, docs) and F4 (the override-file `whole` row).

**Findings**

1. **LOW**: the subtest name `HeldBoltLockFailsOnlyARenderWhoseStoreIsNotWhole` in `internal/heddleengine/render_test.go` no longer matches what it asserts.
   - The same subtest now renders successfully over a blank store, which is not whole, after the lock wait, and refuses only an undecodable one.
   - The CLI step was renamed to `...OverAnUndecodableStore`, but this twin kept the old name.
   - The commit's `Loosened-Check` trailer cites the old name, which would need to stay accurate if the subtest is renamed in a later commit.

Nothing else disagrees:
- The CLI step is restored so later steps still run over a hub with no store.
- The `Render` and `read` docs and the change description match the new behaviour.
- The other Bolt-lock users and docs I found concern writes, and `cmd/lym/passagereader_test.go:65` only uses the refusal text as a sample error.

Outside my lens, not introduced by this fix's intent: the `stayed locked` refusal now fires only when the second read also fails. It drops that read's decode error and says only "run again", which the correctness lens may want to weigh.

No throwaway repositories created.

Tool calls:
- grep for `BoltLockWait`, `BoltLockPath` and the refusal text: sibling readers and tests were not in context.
- grep for "Bolt lock" prose across Go and Markdown: docs outside the changed files were not in context.
- grep of `cmd/lym/passagereader.go`, the engine's `doc.go` and the shuttle passage files for lock or store claims: none of these had been read.
