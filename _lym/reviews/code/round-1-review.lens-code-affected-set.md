```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set, the set each change in the diff forces outside its own lines.

**Changes and their affected sets**

1. **`jacquardVerbTimeout` renamed to `lymVerbTimeout` and moved to `smoke_helpers_test.go`.**
   - Set: `runLymVerb` (smoke_helpers_test.go:229).
   - No other reference to either name is left anywhere in the repo. Covered.
2. **`seedGoRun`, `plantStuckAtRecordSeed`, `readRunStatus` and `runLymVerb` moved from `jacquardrecord_integration_test.go` to `smoke_helpers_test.go`.**
   - Set: the tier-1 tests in `jacquardrecord_integration_test.go`, the new tier-2 test, and both file headers.
   - The imports were adjusted: `time` was dropped, and `shedengine` and `state` were added to helpers.
   - The tier-2 run compiled and passed.
   - The header of `jacquardrecord_integration_test.go` still describes its contents.
   - The header of `smoke_helpers_test.go` was edited but still claims build tags (F1).
3. **New tier-2 test `TestRecordSeedStuck_ResumeRunsDiscussion`, plus `holdDiscussionWriteRunning` and `reseedAsTapestry`.**
   - Set: `waitForCurrentProducer` (now has a new caller), `tiergate`, the PATTERN-test-speed rules (no tier build tag, one tier per file, tier2 for a tmux server), `configengine.LocalFile`, and the `sheddriver` key names `tackler_max_spawns` and `arbiter_max_spawns`, which exist.
   - The doc of `TestRecordSeedStuck_RecoveriesMoveTheRunOntoDiscussion` ("the resume ... needs a tmux server, so this stops at the row the resume runs") is still accurate.
   - Covered, except for F2.
4. **Commit messages.** No `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailers. None is needed: nothing was loosened and no bug was fixed. Covered.
5. **Declared PATTERN changes.** The directive declares none. Nothing to check.

**Findings**

- **F1 — LOW, consistency, `internal/loomcli/smoke_helpers_test.go:1-4`.**
  The diff rewrites this file header, but its last line still says the file "carries the disjunction of its two users' tags".
  The file has no build constraint.
  PATTERN-test-speed forbids a test file's constraint from naming a tier tag (pattern/PATTERN-test-speed.md, "Four tiers").
  The header's "integration-tier and tmux-tier" names old tag names, not tier1 and tier2.
  The header the diff leaves behind therefore misdescribes the file.
  Evidence: smoke_helpers_test.go:1-4, and `grep go:build`, which finds nothing in internal/loomcli/*_test.go.
- **F2 — NIT, consistency, `internal/loomcli/smoke_test.go:229-252` (`waitForCurrentProducer`).**
  The diff adds two callers in `smoke_recordseedresume_test.go:273,280` that kill no driver.
  Two parts of the helper no longer fit them:
  - Its fatal message says "the driver never reached the row this test kills it on", so a failure in the new test would report a kill that never happens.
  - Its doc assumes the fixture's 2-second startup window, which the new test overrides to 600.
  Evidence: smoke_test.go:229-252, and smoke_recordseedresume_test.go:208,273,280.
- **F3 — NIT, consistency, `_lym/landing/summary.md` ("Design decisions", first bullet).**
  PATTERN-config-key-names says a config key named in a doc is written in full, as `&lt;module&gt;.&lt;dotted path&gt;`.
  The summary names the key bare, as `startup_timeout_s: 600`, where it should say `shuttle.startup_timeout_s`.
  Evidence: summary.md, first Design-decisions bullet, and the PATTERN.md entry `PATTERN-config-key-names`.

**Tool calls**

1. A grep for `jacquardVerbTimeout`, `lymVerbTimeout`, the test names and the `loomcli` `doc.go` smoke mentions. The manifest held no repo-wide search for stale references to the renamed and moved symbols.
