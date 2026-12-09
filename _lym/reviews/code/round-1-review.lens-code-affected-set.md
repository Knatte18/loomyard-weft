```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. I checked what the diff's changes force outside the lines they touch.

**Per change, the set found and whether it is covered:**

1. **`configChangeNotice` drops keys absent on both base and parent, on a beam landing only** (`internal/landingshed/finalize.go:953`, `:975-976`)
   - Callers: `finalize.go:603` (`landHeld`) and `finalize.go:653` (the notice passed to `leadQueued` and the landing path). Both take the notice string and need no change. **Covered.**
   - Beam-landing marker: `deps.go:602-604` documents that a non-nil `BeamRecord` marks a beam's landing. Production sets it only for `RecipePawl` (`internal/loomcli/landingdeps.go:94-95`), which is the beam's own landing, as the Goal asks. **Covered.**
   - Unit test: `finalize_test.go:932-939` and `:1005-1012` add a beam row. The task row at `:973` still asserts `shuttle.model: base absent, tip x, parent absent`. **Covered.**
   - Integration test: `finalize_integration_test.go:552` asserts `loom.task_setting: base absent, tip <branch>`. It builds its deps through `NewTestDeps`, and `newTestDeps` (`publish_test.go:57`) leaves `BeamRecord` nil, so it is a task landing and stays correct. **Covered.**
   - Shared fixture: `internal/testkit/envkit/envkit.go:316` sets a non-nil `BeamRecord`, so a landing built from it is now a beam landing. No envkit-based test asserts a named absent/absent key: `battencli/lifecycle_integration_test.go:2066` only reads `ReadConfigChanges` and asserts no notice text. **Covered.**
   - Source of `KeyChange` (`internal/configengine/changedkeys.go`): unchanged. The diff uses the `AbsentValue` sentinel it defines (`:13-14`, `:54`), which is the same sentinel `ChangedKeys` writes. **Covered.**
   - Docs: no doc, stencil or spec lists the notice's exclusions. `docs/overview.md` has no entry for the config notice. `docs/research/rewrite/shrink-estimate-2026-11-18/landingshed-spec.md:101` describes the notice only in general terms and is a research snapshot. **Nothing left stale.**
   - PATTERN entries:
     - `PATTERN-config-key-names`: the new comment names `beam.account`, `beam.task_account` and `beam.pull_request` in full. **Covered.**
     - `PATTERN-config-layers`: config meaning is unchanged. **Not touched.**

2. **Doc comment rewritten** (`finalize.go:922-934`): nothing outside the function depends on it. **Covered.**

3. **File-length ratchet** (`cmd/lym/filelength_test.go:43`): the entry drops from 1712 to 1711, and `wc -l` on `finalize.go` gives 1711. The file shrinks, as `PATTERN-file-length` requires. **Covered.**

4. **Commit message** (a86120f33): it says a beam's landing no longer names a key that neither the fork point nor the parent holds, and the diff matches that. It has no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer. The board entry is labelled `enhancement`, so it is no bug fix that needs `Root-Cause:`. **Covered.**

5. **Declared PATTERN changes:** the directive declares none, so there is nothing to land. **Covered.**

**Findings:** none.

**Tool calls:**
1. grep for every file mentioning the notice text, `configChangeNotice` or `ConfigChanges`: to find callers, tests and docs outside the manifest.
2. grep of docs and specs for the notice and beam keys, plus the integration tests' notice assertions: to find docs and fixtures that describe the notice.
3. grep of `overview.md`, `README` and specs for the notice and `task_account`: to confirm no doc lists the exclusions.
4. read `envkit.go:300-330` and grep `_test.go` files for `base absent`: envkit sets a non-nil `BeamRecord`, so its landings became beam landings, and I needed to find assertions that might break.
5. read `finalize_integration_test.go` (`newFinalizeAt` and `requireOneConfigNotice`) and grep where `BeamRecord` is set in tests: to check whether the integration assertion runs as a beam landing.
6. grep `battencli/lifecycle_integration_test.go` for notice assertions: it uses `ConfigChanges` and may build its deps through envkit.

I created no throwaway repositories.
