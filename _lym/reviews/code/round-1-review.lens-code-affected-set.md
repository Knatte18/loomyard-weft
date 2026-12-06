```yaml
lens: code-affected-set
outcome: reported
```

I reviewed the code-affected-set lens: what the diff's changes force outside the lines it touches.

Per change, the set I found:

- `placeTitle(Target)` became `placeTitle([]Target)`.
  - Callers: `overviewText` only (`internal/heddleengine/overview.go:116,120`). Updated.
  - Allow entry `internal/heddleengine/overview.go#placeTitle#system prompt` (`contracts/stencils/engineterms_test.go:73`). Still used: the new literal `"system prompt of "` (overview.go:181) matches the case-insensitive pattern (engineterms_test.go:51), so the allow is not stale. Covered.
- `placeReach(Target)` became `placeReach([]Target)`, and `fileReach` was split out.
  - Callers: `overviewText` only. Updated.
  - Allow entry `overview.go#placeReach#system prompt` (engineterms_test.go:74). The literal `"Appended to the system prompt of "` now sits in `placeReach` (overview.go:220), not `fileReach`, so it still matches the allow. `fileReach` holds no "system prompt" literal. Covered.
- `entrySummary(Target, …)` became `entrySummary(bool, …)`.
  - Callers: `overviewText` and `textPlaceText` (overview.go:116,311). Both updated.
  - No other callers in the package that my context shows.
- `overviewPlace.target` became `targets`, `tableRows` and `object()`.
  - Readers: `overviewText`, `textPlaceText` and `objectPlaceText` (overview.go:325, `foldObjects(place.targets[0], …)`). All updated. The type is unexported and confined to overview.go.
- `overviewPlaces` grouping and the new `reachedTableRows`.
  - Callee `reachesFileTarget` (`target.go:139`) is unchanged and its contract still fits.
  - `targetTable` is read-only here.
- HEDDLE.md output shape: one row and one section per place set, with combined titles.
  - Tests: `TestRenderOverview` (overview_test.go) was updated. Of the other readers, `replayer_test.go:179–217` checks only that the entry is named or that two renders are equal. `boltreplay_integration_test.go:73,145` checks render and existence. `hubreconcile/ensure_integration_test.go:913–1009` checks tracking and commit membership. None asserts the per-file layout. Covered.
  - Docs:
    - `pattern/PATTERN-heddle-instructions.md:41` says "shows every entry heddle holds", which is still true.
    - `docs/overview.md:375` says "overview of every entry", still true.
    - The `internal/heddlecli/cli.go:58–61` help says "HEDDLE.md, the overview of every entry", still true.
    - `overviewIntro` (overview.go:28) says agents-file "lands in both agent files", still true.
  - Covered.
- The `doc.go` package doc line was added. It agrees with overview.go's behaviour. Covered.
- Rules and patterns:
  - `PATTERN-heddle-instructions`: rendering still goes only through `heddleengine`. Fits.
  - `PATTERN-file-length`: overview.go is about 410 lines. Fits.
  - `PATTERN-config-key-names`: the diff names no config key. Fits.
  - `PATTERN-test-only-code`: `joinedList`, `reachedTableRows` and `fileReach` are reached from production `RenderOverview`. Fits.
  - Declared PATTERN changes: the directive declares none, so there is nothing to land.
- Commit message: one commit, `5a450373c`. It has no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer, and none is needed. It is an enhancement, not a bug fix, and it widens no assertion. Its removed assertion, the one that rejected the claude-prompt section, is held more strictly by the new `absent` loop (overview_test.go, `"## System prompt of every claude session\n"`). Its claims match the diff. Covered.

Findings: none.

Tool calls:
1. The `engineterms_test.go` key/allow mechanics and the docs that name HEDDLE.md. My context had only the allow-key lines, not how terms match or which docs describe HEDDLE.md.
2. The `system prompt` term pattern's case sensitivity, and the HEDDLE.md line in `PATTERN-heddle-instructions.md` in context. I needed these to judge whether the lowercased literal still matches the allow and whether the pattern text stays true.
3. The `heddlecli` help text and the specs, for descriptions of the HEDDLE.md layout. These were not in context.

Throwaway repositories created: none.
