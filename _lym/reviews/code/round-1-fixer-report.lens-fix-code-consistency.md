```yaml
lens: fix-code-consistency
outcome: reported
```

Task: fix-code-consistency check of the F1 doc fix in `internal/burlerengine/doc.go`.

Findings whose set I left unchecked: none.

no findings

The new `doc.go` text agrees with the three spellings and the 4-character minimum in `namedByAmendment`, and with its doc comment. The other places I found that describe the exemption name no spellings, so none went stale: the `AmendingTexts` field comment, `burler-review-format.md:110`, `burler-step-review.md:60` and `shedadapters/doc.go:237`.

Tool calls:
1. Repo-wide grep for descriptions of the amendment match (the F1 set). My context only had a grep for "leading number".
2. Grep for the `AmendingTexts` field comment and its setters. The first grep left out `roundcheck.go`, and my context had not shown the field declaration.
