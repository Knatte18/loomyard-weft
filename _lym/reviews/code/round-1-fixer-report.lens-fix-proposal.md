```yaml
lens: fix-proposal
outcome: reported
```

No findings.

I tried to break the F1 proposal and could not.

- **Pure object place:** `claude-settings` is the only JSON-object row in the target table (`target.go:99`). A place made only of JSON targets is therefore a single-row group, so `place.targets[0]` in `objectPlaceText` is still the right target. Its reach keeps both lines.
- **Mixed text and JSON group:** `object()` is now false, so the group renders as markdown text. The JSON target's reach drops the trailing "What heddle merges in..." line, so no promise is left without an object after it. Each entry's JSON shows in a fence. Only the table summary for such an entry comes out as the first non-heading line, such as `{`. That is cosmetic and appears only for a hand-edited store, which the review already scoped out.
- **Shared reach line:** `placeReach`'s `slices.Contains` dedup still works. A mixed group gives the plain "Rendered at every worktree's anchor." line and the shortened JSON line, which differ. A pure object place yields one two-line string.
- **Empty target list:** `object()` would be true for an empty list, but `overviewPlaces` creates a place only when `rows` is non-empty. The case is unreachable.
- **Callers:** `placeReach` and `fileReach` have no callers outside `overview.go`. The `engineterms_test.go` allow key on `placeReach#system prompt` still matches its literal.

Throwaway repositories created: none.

Tool calls:
1. `grep JSONObject` over `internal/heddleengine`, non-test files. I needed to know whether more than one JSON-object target exists, and my context did not hold the target table.
