```yaml
lens: fix-consistency
outcome: reported
```

Findings (lens fix-consistency):

1. **LOW** — `internal/planparser/handle.go:154`, the twin of the F2 edit. The comment there still says a Rename to-side's unit comes "from the RESOLVED old side". F2 fixed only `fileUnitRuleApplies` at line 175. The same premise stays stale on the ahead path, where the Unit comes from the Old glyph as parsed against the plan, with no resolve answer.
   - Evidence: the grep hit at `handle.go:154`.
   - `validate.go:783`, `planparser/handle_test.go:149` and `planglyph/handle_test.go:161` use the same "resolved old side" wording. They are lowercase and minor, but they share the premise.

2. **LOW** — the F1 test rewrite sits under a doc comment (`planglyph/handle_test.go` ~lines 442-446) that still says only "A member the snapshot plan creates with no declaration head stays unresolved". The subtest now also covers a Rename New side, which that sentence doesn't mention. It isn't false, only narrower than the test.

No other disagreement found. The F2 wording matches `renameOldSymbol`'s two paths. The F1 detail string "rename it once that dependency merges" matches `handle.go:166`.

Calls made:
- `grep` for "resolved old side" across `internal` and `contracts`: to find twins of the F2 wording, which my context lacked.

No throwaway repositories created.
