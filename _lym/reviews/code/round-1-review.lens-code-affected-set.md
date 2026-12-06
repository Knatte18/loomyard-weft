```yaml
lens: code-affected-set
outcome: reported
```

I checked what the diff forces outside its own lines and found one MEDIUM finding.

Per change, the set I found:
- **`configreg.MoveSettings` keeps its signature and contract:**
  - Callers: `internal/configreg/runsettings.go:467`, the JSON run-settings mover, and `TestMoveSettings` in `runsettings_test.go:437`. Covered.
  - `doc.go` gains a `SettingsMover` line that matches the code. Covered.
  - No doc under `docs/`, `pattern/` or `PATTERN.md` names `MoveSettings` or `crossMoveTable`. Covered.
- **New `SettingsMover`, `NewSettingsMover` and `Move`:** the one production caller is `internal/configsync/hubbase.go` (`moveSettingsBlocks`). Covered.
- **`ReconcileHubWideAt` split into the shell, `readHubBaseFile` and `decideHubBaseFile`:**
  - Callers: `internal/fabriccli/fabric.go:702` (`Apply` only), `internal/fabriccli/clone.go:73` (`Apply` only), `internal/configcli/hubwide.go:208-239` (`SeedDefaults`, `PruneUnknown`) and `internal/hubreconcile/walk.go:272` (`Apply`, `SeedDefaults`).
  - Its `Result` shape and its write rules are unchanged for every one of them.
  - Its doc comment and the file header in `configsync.go:1-21` still describe the behaviour.
  - The new failure case reaches two of these callers. Not covered; see finding 1.
- **Four test functions renamed from `TestReconcileHubWideAt_*` to `TestDecideHubBaseFile_*`:** every other mention of the old names sits in `docs/research` measurement data and reports (`calls.tsv`, `tests.tsv`, `candidates.tsv`, the 2026-11-27 and 2026-12-06 tables). Those record past runs, which the prose rules exempt. Covered.
- **`//testtiming:keep` text on the prune test:** it was edited to drop the dry-run bytes, which the test no longer asserts. Covered.
- **Study preamble and index entry for `test-time-remeasure-2026-12-06`:** both outcome texts are updated in the same diff, as `PATTERN-research-preamble` asks. Covered.
- **PATTERN entries:**
  - The directive declares no PATTERN change, so there is nothing to land.
  - No `configsync` or `configreg` entry turned up in a file-length ratchet list. `configsync.go` shrinks and the new `hubbase.go` is short.
  - `PATTERN-test-only-code` holds: `lookupModule`, `appliedHubBase` and the test dirs live in `_test.go`, and `NewSettingsMover` is reached from production.
  - `PATTERN-config-layers` holds: no move-table or meaning change.
- **Commit messages:**
  - No `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailers.
  - The assertions taken out of the converted tests are held again by the decision rows or by `TestReconcileHubWideAt_WritesOnlyOnApply`, so none needs a `Loosened-Check:` trailer.

Finding 1:
- **Severity:** MEDIUM
- **Class:** scope
- **Location:** `internal/configsync/configsync.go`, `readHubBaseFile`
- **Summary:** it now reads the template base of every seed-only module, before the decision's early return for an absent non-hub-wide file without `SeedDefaults`. If `models.template-base` beside an absent `models.yaml` can't be read, the run now fails. Two callers that pass `HubWideOptions{Apply: true}` without `SeedDefaults` inherit that failure:
  - the fabric verb at `internal/fabriccli/fabric.go:702`;
  - clone at `internal/fabriccli/clone.go:73`.

  Before, the template base was never read in that case. The board entry asks for a test-speed rewrite and licenses no new failure path. Neither the doc comment nor these callers' comments mention the new failure.
- **Evidence:**
  - diff piece 004, `readHubBaseFile` (`if m.SeedOnly { readTemplateBase ... }`, with no absent or `SeedDefaults` guard);
  - `hubbase.go` `decideHubBaseFile`, first `if` (early return for `!m.HubWide && !in.present && !seedDefaults`);
  - `internal/configreg/configreg.go:183` (`models` is `SeedOnly` and not `HubWide`);
  - `internal/fabriccli/fabric.go:702` and `internal/fabriccli/clone.go:73`.

Tool calls:
1. Searched the repo for the four old test names, the ratchet and doc mentions of `MoveSettings` and `crossMoveTable`. My context didn't hold references outside the diff.
2. Listed non-test files that import `configsync` and checked for a ratchet entry, the `configsync.go` file header, and the report's ranked-package section. My context lacked them.
3. Read the production callers of `ReconcileHubWideAt` with their options, and the seed-only module registrations. I needed them to tell which callers reach the new failure.

I created no throwaway repositories.
