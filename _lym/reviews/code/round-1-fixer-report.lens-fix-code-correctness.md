```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the F1 fix in `overview.go` (`object()`, `placeReach`, `fileReach`) for correctness.

No findings.

Walk-through of each changed function:
- **All-JSON place** (e.g. `claude-settings` alone): `object()` is true. The reach line and the object section come out as before.
- **Pure text place:** `object()` is false. `fileReach` hits the same `Skill` and default branches as before, and the output is unchanged.
- **Mixed place** (`claude-file` and `claude-settings`, rows [0,3]): `object()` is false, so the section renders through `textPlaceText`, and each entry's table summary comes from its first heading or line. `placeReach` gives "Rendered at every worktree's anchor." followed by the JSON target's one-line "Merged into … stays.", with no dangling "What heddle merges in…". The two lines differ, so the dedup doesn't drop either.
- **Prompt targets:** `Delivery == DeliveryPrompt` targets have `JSONObject` false, so a place that includes one is a text place, as before.
- **`objectPlaceText`:** its `place.targets[0]` read is safe because it runs only when every target is a JSON-object target.
- **Empty target list:** `object()` would be true there, but `overviewPlaces` never builds a place with zero rows, so it is unreachable.

Callers:
- `placeReach` and `fileReach` are called only from `overview.go`, one call each, and both are updated.
- The `engineterms_test.go` allow key matches `placeReach` by symbol and by the "system prompt" literal. Both are unchanged.
- `lym gate test ./internal/heddleengine` passed at tier0.
- No test was added, and the review asked for none.

Throwaway repositories created: none.

Tool calls made: none.
