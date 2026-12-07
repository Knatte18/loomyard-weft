```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set check of the F1–F3 change set.

Unchecked findings: none. F1 and F2 were searched with one call each. F3 was checked from context, where `loom` is the single value the review chose to cover plan validation, batching, re-sign checks and the failure trace.

no findings

- F1: no non-default import name of quarry's `glyph` package (dot, blank or alias) appears under `internal/` or `cmd/`. The scan now handles every import name the file gives the path.
- F2: the other "C# re-sign" mentions describe the csharp kind's own code, or the carrying of arrows into the plan. None states the batch boundary rule that `Batch`'s doc covers. `docs/languages.md:114` describes the `csharp` kind itself and stays accurate.

Tool calls:
- grep for C#/csharp near "re-sign" in `internal`, `cmd`, `docs` and `PATTERN.md`: the earlier search covered only two literal phrases in Go files.
- grep for named, dot or blank imports of `quarry/glyph`: my context did not show the import forms in use across the tree.
