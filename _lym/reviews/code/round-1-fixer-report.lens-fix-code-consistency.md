```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check that the F1 and F2 changes agree with their sibling code, tests and docs.

Findings whose set I left unchecked: none.

no findings

Calls:
1. Read the `landingshed` rows of the line-count ratchet and the file lengths: my context lacked whether the added lines in `finalize_batch.go` moved a ratcheted file.
2. Searched for every `DetachDeps` literal and `Detach.*` seam path (F2's set): my context held only some of the sites.
3. Searched docs, `pattern` and non-test Go for the discard behaviour and `StatusDirty` (F1's siblings): my context held only the `PATTERN` and overview hits.

No throwaway repositories created.
