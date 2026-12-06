```yaml
lens: fix-consistency
outcome: reported
```

Task: check the F1 change set in `overview.go` (`object()`, `placeReach`, `fileReach`) against its siblings.

No findings.

- Callers: `placeReach` and `fileReach` have no other caller than `overviewText` (grep in context shows only `overview.go`), and the call site passes `place.object()`.
- `place.object()` is also used by `entrySummary` and `textPlaceText`. A mixed group now reads as text in all of them, so the table row summary, the section body and the reach line agree.
- `objectPlaceText` reads `place.targets[0]` and is reached only when `object()` holds, so every target is a JSON-object target and `targets[0]` is representative.
- The `engineterms_test.go` allow key `placeReach#system prompt` still matches the unchanged "system prompt" literal in `placeReach`.
- The `object()` and `fileReach` doc comments match the new behaviour. The `overviewText` and `overviewPlace` docs stay correct.

Tool calls: none; my context already held the changed file and the grep results.
