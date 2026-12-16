```yaml
lens: fix-code-consistency
outcome: reported
```

No findings.

Task: check the change set against the sets each finding names, through the consistency lens.

Searches, one per finding set:
- **F2 (`pattern-file` literal):** The remaining `pattern-file` occurrences are prose only: `heddleengine/doc.go:49`, `store.go:346`, `render.go:303`, `heddlecli/doc.go:56`, `placement-rules.md:22` and `PATTERN-heddle-instructions.md:45`. No remaining code or help-text literal. The unexported `patternFileTarget` is gone from the non-test Go code searched.
- **F7 (PATTERN.md-alone wording):** I searched for "does not hold" and `LivePattern` and found no remaining PATTERN.md-only wording beyond the sites the fix changed. The grep was broad and mostly matched unrelated code, so this is weaker than a targeted search.
- **F5 (`entryLinkTailRe` capture group):** The other users are `check.go:72`, `local.go:72` and `local.go:95`. All three call `ReplaceAllString` with `""`, which the added capture group does not affect. `CommittedEntries` has a single non-test caller, `importpattern.go:41`.
- **F8 / F6:** The writers-list wording appears only in `cli.go:155` and `override.go:17`. Both are doc comments about `set` and `remove` and need no change. The `name it in the change description` text is gone from `contracts`, `pattern`, `internal` and `docs`, so both darn fragments were covered.

Unchecked: whether the other PATTERN docs outside `pattern/PATTERN-heddle-instructions.md` still describe `import-pattern` or the landing write as non-rendering.

Tool calls:
1. One batched grep across `internal`, `contracts`, `pattern`, `cmd` and `docs`. It reran the F2, F7, F5, F8 and F6 set searches, which my context lacked.

No throwaway repositories created.
