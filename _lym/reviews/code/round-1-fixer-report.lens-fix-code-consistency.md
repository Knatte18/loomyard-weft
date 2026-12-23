```yaml
lens: fix-code-consistency
outcome: reported
```

Task: consistency check of the fixer's change set against its siblings, docs and finding sets.

Sets left unchecked: none, though I took the F2 seam-asking functions from the fixer's earlier grep rather than rerunning it, and saw no dropped member.

- **LOW**: `_lym/landing/summary.md`, "To check by hand".
  The new sentence "Faults were put into the production code for the assertions on the child's anchor, the unset seams, …" claims more for the unset seams than was tried.
  The break runs removed the check only in `PushPairAnchored`, `coalescePushSides` (`CoalescePushRequest`), `TakeOverRule` and `ReadUpstreamTakeover`.
  No run broke the `OriginRunStatus` or `OriginCodeTip` checks.
  The `OriginRunStatus` row would also still pass without its outer check, since `originStatusBytesAtTip` in `internal/fabricengine/snapshotorigin.go` refuses the same seam.
  The sentence should name the verbs that were tried, and the fixer-report should say the other two rows were not red-checked.

I found no other inconsistency.
The old step names and `missing-origin` no longer appear outside unrelated research data files, and the branch's `docs/research` additions claim no lost cover that the fix has restored.

Tool calls:
- Diffed `docs/research` and searched for stale names and figures: my context did not show the doc changes, and the output was too large to read.
- Reran it, narrowed to added words and matching files: needed to read the result.
