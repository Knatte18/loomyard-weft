```yaml
lens: fix-consistency
outcome: reported
```

Task: check the F1/F3 change set for consistency with its surroundings (lens fix-consistency).

**LOW — `_lym/landing/summary.md` (Changes / Tests sections):** the description is stale after the F1 fix.
- It says `codexengine/instructionfiles.go` "keeps its behaviour", and it lists no change to the launch manifest.
- The fix changed `internal/shuttleengine/codexengine/manifest.go` (`claudeFileCandidates` now emits an omitted `CLAUDE.md` item) and `manifest_test.go` (the `AutonomousSpecWithSkills` row and the verdict expectation).
- Neither appears in the summary, so the description under-reports the diff.
- The summary also contains no manifest sentence for the omitted item to pair with F2's PATTERN decision.

**No other findings.**
- The other `DeliveryNative` use outside tests, `claudeengine/manifest.go:310`, is a separate engine's resolution and is unaffected.
- `pattern/PATTERN-engine-parity.md:18-19` defines native and omitted generically and agrees with the new omitted item.
- The `claudeFileCandidates` doc comment was updated to match the new branch.
- The new omitted condition (`dir == workDir`, a heddle-rendered override) repeats the rule in `claudeFileIsUnread` (`instructionfiles.go:119`).
  The two agree today, and the `!pointed` guard is redundant but harmless.
- `wantVerdict` is now keyed on `tt.unmarked`, matching the two rows with no rendered override.

Throwaway repositories created: none.

Tool calls made (2 of 6):
1. Grepped `DeliveryNative`, `native` and `manifest` across the code, `pattern` and `docs`, to find twin uses of the changed delivery and sibling text. My context lacked those cross-file hits.
2. Read `_lym/landing/summary.md` lines 1-45, to check whether the description covers the manifest change. My context held only lines 35-45.
