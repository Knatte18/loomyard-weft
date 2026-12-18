```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposal for F1 as the fix carried it out.

no findings

I checked the new `doc.go` sentences against `namedByAmendment`, using what was already in context:
- All three spellings match the code.
- The 4-character minimum applies to each spelling, as the new text says.
- The whole-token rule matches `containsToken`.
- The only case the wording overstates is an all-zero number such as `00-slug`, where no unpadded name is produced. The review already weighed that case, and no plan card uses it.

Tool calls: none.
