```yaml
lens: fix-consistency
outcome: reported
```

Findings (no BLOCKING):

1. **LOW** — `contracts/stencils/webster/webster-template-master.md:137` (untouched twin of the `renames` sentence just above it). The `renames` line says a terminal `recover-batch` digest lists every earlier attempt's renames. The `signature_changes` line still describes only the batch's own report. After F5 a done, stuck or dead recovery digest also lists earlier attempts' changes, so Master's stencil is stale. `doc.go` and the summary were updated; this stencil was not.

2. **LOW** — `contracts/stencils/webster/webster-body-implementer.md:21`. The sentence still reads "This is the immediately preceding batch's own persisted digest". F6 now appends `earlier signature changes=` taken from batches before it, and the added lines say so. The opening sentence contradicts that.

3. **LOW** — `internal/websterengine/recordbatch.go:137`. The way-forward text for dropped Create targets says `recover-batch` "re-runs the done-check at HEAD without spending a recovery". F4 and F12 changed the condition to a clean worktree at the failed head, or above it by parent merges alone. F2's dead-end text and `doc.go` state the new condition. This sibling, shown to the parent in every create-not-done refusal, does not. The same text also tells the parent to spell the target "as the card spells it", but the test fixtures show the parsed ref is root-prefixed with a trailing `#` (`backend/internal/only/new.go#`), not the card's raw text. That wording was already there, not introduced by the fix.

4. **No finding, checked:** the batch-start reset is the only place that clears `Recoveries`. The grep shows no other site, Weaver included, that clears `EarlierRenames` or `EarlierBatchGates`. So `webstercli/reset.go` has no twin that needs the new `EarlierSignatureChanges` clear. The help text and summary describe it consistently.

Tool calls (2 of 6):
- One `grep` for sites that reset a record's recovery or earlier-attempt fields, to find twins of the `reset.go` change. The context only held the edits I made.
- One `sed` on the Master stencil's digest-field section, which the context lacked.

No throwaway repositories created.
