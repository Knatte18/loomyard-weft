```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. For each change the diff makes, I found what calls, reads, asserts or documents it, and checked whether the diff leaves any of it wrong.

**Per change: what depends on it, and whether it is still right**

- **Shared manifest keys (F1):** `internal/shuttleengine/manifest.go` now declares the keys. Both engines' `manifest.go` use them.
  - No production code still spells the removed private constants or the literals. The only other spellings are `docs/research/weaver-bench-quality-review/review.md`, which is a historical report.
  - Tests in `claudeengine/manifest_test.go`, `codexengine/manifest_test.go`, `shuttleengine/manifest_test.go`, `run_test.go`, `shuttleparity/compare_test.go` and `report_test.go` keep literal expected keys. That follows the testing rule that expected values come from literals, so I am not filing it.
  - Covered.
- **`MissingItemWayForward` (F4):** used by `shuttlecli/manifest.go:29,72`, `seats_test.go:327` and `producers_test.go:605`. Nothing spells the text a second time, and no doc or stencil quotes it. Covered.
- **`readHeddleStanding` / `standingFromHeddle` (F9):**
  - The caller is `cmd/lym/main.go:192` (`InstallPassageReader`).
  - The reader contract in `internal/shuttleengine/passages.go:29-43` already logs a reader error and launches anyway, so it is consistent with the change.
  - Production reads `Standing.FileEntries` only in `claudeengine/manifest.go:249` and `codexengine/manifest.go:216`, the manifest candidates. That confirms the new doc's claim that "the file entries serve only the launch manifest".
  - Covered.
- **`manifestEngines` (F7):** called by `manifestReportOf`. Its doc carries the hook/probe bound the old comment held. `pattern/PATTERN-engine-parity.md:55` states the same bound. Covered.
- **shuttlecli `TestMain` sets `codexengine.LymBinary`:** the seam is declared at `codexengine/codexengine.go:22-25`. Covered.
- **`fannedBurlerPrefix` in `seats.go`:** used by `buildBurler` and `seats_test.go`. Covered.
- **Parity fixture `claudeDir` moves to `base/.claude` (commit 7e5387c2a):**
  - `addPlugin` and `addSkills` derive their paths from `claudeDir`, and the producers test shares the fixture.
  - A default-account Claude launch unsets `CLAUDE_CONFIG_DIR` and reads `~/.claude` (`claudeengine/accountenv.go:109-117`), so this move is what the new non-empty-channel checks need.
  - No assertion is loosened.
  - Covered.
- **New gate layer in the parity fixture (`gateLayerRefusing`):** read against PATTERN-test-stand-ins. Not covered; see finding 1.
- **The new shuttlecli test's hand-written config layers:** read against PATTERN-test-stand-ins. Not covered; see finding 2.
- **Commit messages:** the F9 commit carries a `Root-Cause:` trailer naming the defect the diff removes. No `Pattern-Departure:` or `Loosened-Check:` trailers exist, and none is needed. Covered.
- **Declared PATTERN changes:** the directive declares none. Nothing to check.

**Findings**

1. **BLOCKING, design.** Location: `internal/shuttleparity/seats_test.go#gateLayerRefusing` (diff lines 98-107; used at seats_test.go:129).
   - Summary: the new parity-fixture gate layer is gateslot's config file built by string-editing `gateslot.ConfigTemplate()`. That is a new hand-edited stand-in for another module's config, and PATTERN-test-stand-ins forbids it.
   - Evidence: `pattern/PATTERN-test-stand-ins.md:21-23` says a config file is written "by `configengine.Set` over that module's template. The test edits no byte of either." Line 85 adds "No change adds a stand-in this rule forbids."
   - Fix: write `gate.refuse_raw` through `configengine.Set(dirs, gateslot.ConfigSpec(), <layer>, pairs)`. `internal/beamcli/dobbydeps_integration_test.go:122` shows the call.
2. **BLOCKING, design.** Location: `internal/shuttlecli/manifest_test.go#TestManifestEngines_CodexPrepareRunsNoHookOrProbe` (diff lines 79-81).
   - Summary: the new test hand-writes the `codex.yaml` and `claude.yaml` config layers as YAML literals. These are configs of `codexengine` and `claudeengine`, so the test adds another hand-written stand-in for another module's config.
   - Evidence: the same rule at `pattern/PATTERN-test-stand-ins.md:21-23,85`. The older fixtures in `internal/shuttleengines/codexlaunch_test.go:46-47,81-82` predate the rule and are standing fakes, not a licence.
   - Fix: write the `sandbox_mode` and `session_scope.enabled` values through `configengine.Set` over each engine's `ConfigSpec()`. `internal/shuttleengine/claudeengine/config_test.go:254` shows the call.

I created no throwaway repository.

Tool calls:
1. Grep for leftover spellings of the removed constants, the passage-reader contract docs, and the `codexengine.LymBinary` seam. My context held only the diff and none of their remaining references.
2. Read `internal/shuttleengine/passages.go:15-50`, the reader contract, to check the F9 behaviour change against it.
3. Grep for production readers of `Standing.FileEntries`, to verify the new doc's claim that the file entries serve only the manifest.
