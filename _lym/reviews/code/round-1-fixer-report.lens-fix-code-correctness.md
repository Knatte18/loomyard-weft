```yaml
lens: fix-code-correctness
outcome: reported
```

Task: fix-code-correctness check of the change set (test edits for F1–F7, F9, F10 and the figures in the description).

no findings

I traced each added or changed branch from context, including the cleanup paths, the order of the flow steps and the state each step leaves behind, and found no wrong result, broken caller or added test that passes with its defect in place.

Two limits, neither a finding:
- In the unset-seam step, the no-paths rows for `ReadUpstreamTakeover` and `OriginRunStatus` would still pass if only the outer check were removed. The inner check in `originStatusBytesAtTip` still refuses with the same seam, so behaviour holds.
- The `OriginCodeTip` rows were not red-checked separately.

No further tool calls made.
