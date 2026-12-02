```yaml
lens: code-correctness
outcome: reported
```

Lens code-correctness: run each function and branch the diff adds or changes on a concrete input, including boundary and failure cases.

**Per function or branch: the case run, and whether it is correct**

- `readHeddleStanding` (`cmd/lym/passagereader.go:15`)
  - `Passages` fails: it returns a zero `Standing` and the error, as before. Correct.
  - `Passages` succeeds and `FileEntries` fails: it passes that error to `standingFromHeddle` and returns nil error, so the passages are kept. Correct.
  - Both succeed: `standingFromHeddle(p, f, nil)` returns both sets. Correct.
- `standingFromHeddle` (`cmd/lym/passagereader.go:29`)
  - nil passages and nil error: `Passages` is an empty non-nil slice and `FileEntries` is an empty non-nil slice, as `toShuttle` returned before. Correct.
  - Non-nil error with non-empty file entries: it logs a warning and returns the passages with nil `FileEntries`. The error is reported, not swallowed. Correct.
- `manifestMissingWayForward` (`internal/shuttlecli/manifest.go:29`): `MissingItemWayForward + ", and run no Codex bench of this seat until the verb passes"` is byte for byte the old concatenated literal. Correct.
- `manifestEngines` (`internal/shuttlecli/manifest.go`): same `NewWithSeams` call and seams as the old inline call. On error, `manifestReportOf` still returns it. Correct.
- Key constants (`internal/shuttleengine/manifest.go`): each value equals the removed private constants in both engines (`prompt-engine`, `hand-written`, `question-deny`, `batching-nudge`, `deny-notice`, `creel-trust`, `subagent-passage`, `heddle-file/`). Each use site maps to the same key. The keys Codex alone uses (`sandboxModeKey`, `instructionsSizeKey`) and Claude's `settingsKey` stay. Correct.
- `fannedBurlerPrefix` (`internal/shuttleparity/seats.go`): `"fanned"` is the old literal, so the profile is unchanged. Correct.
- `gateLayerRefusing` (`internal/shuttleparity/seats_test.go`): the template line `refuse_raw: []` (`internal/gateslot/template.yaml:67`) becomes `refuse_raw: [go test]`, which YAML reads as the one string "go test". If the template ever lacks the line, the test fails loudly. Correct.
- `refuseRawRowNames`, current `shellguard.Rows`: `Rows` adds `refuseRawRow` only when the list is non-empty (`internal/shellguard/rows.go:785-786`), so the helper returns that row's name. Correct today.
- `refuseRawRowNames`, boundary of an empty result: if `Rows` stops adding a distinct row for a non-empty list, the helper returns nil. The refuse-row loop in `TestSeats_CodexManifestHoldsClaudes` then checks nothing and passes. See finding 1.
- Burler seat checks in `TestSeats_CodexManifestHoldsClaudes`:
  - `SeatRole(ReviewChairRole(""), "assist")` gives `burler-review-assist`, and for `"fanned"` gives `fanned-burler-review-assist` (`internal/seatengine/table.go:68`, `internal/burlerengine/review.go:29`).
  - The `"fanned-"` prefix filter skips every solo seat, and the counter stops a run with no fanned seat from passing.
  - Correct.
- Channel and guard collection across subtests: the subtests are serial, so the maps are filled without a race. A subtest that hits `Fatalf` adds nothing, but that subtest fails anyway. Correct.
- `TestRunner_Start_KeepsTheManifestCopy`, row `AFailedStrandRegistrationLeavesNoCopy`:
  - `AddStrand` fails, and `Start` removes the run directory and returns before `saveRunState` and `copyManifest` (`internal/shuttleengine/run.go:751-757`, `:814`).
  - The test asserts an error and no manifests entry, and returns before the done-run checks.
  - If `copyManifest` moved above `AddStrand`, a manifests directory would be left and the row would fail. Correct.
- `TestPrepare_WritesTheManifest`, row `SubFolderAnchorKeysEachInstructionFileFromTheRepositoryRoot`:
  - It writes `sub/CLAUDE.md` and sets `f.engine.dirs.Anchor` before `Prepare`, while the repository root keeps `.git` and its own `CLAUDE.md` (`internal/shuttleengine/claudeengine/manifest_test.go:262-264`, fixture at `:55-56`).
  - It expects the root-relative keys `CLAUDE.md` and `sub/CLAUDE.md`. Correct.
- `TestManifestEngines_CodexPrepareRunsNoHookOrProbe` fixture paths: CLAUDE_CONFIG_DIR is the plugin's `configDir`, and the Codex config sets `sandbox_mode: auto`. Under the seams the expected items follow from `UnrunHooks` and `ConfiguredSandbox`. Its wiring is correct; whether it proves the probe did not run belongs to the code-tests lens.
- `TestMain` (`internal/shuttlecli/testmain_test.go`): `codexengine.LymBinary` now points at the stand-in, so a Codex `Prepare` in the package's tests resolves a lym path. Correct.

**Findings**

1. LOW, design. Location: `internal/shuttleparity/seats_test.go#refuseRawRowNames`.
   - Summary: when `refuseRawRowNames` returns no names, the refuse-row check in `TestSeats_CodexManifestHoldsClaudes` passes without checking anything. That happens if `shellguard.Rows` stops adding a distinct row for a non-empty refuse list. The test then no longer pins the F5 refuse_raw row it was added for.
   - Evidence: `internal/shellguard/rows.go:784-786`, where the row is appended only under `len(refuseRaw) > 0`; and the `for _, name := range refuseRawRowNames()` loop in the diff `006-internal-shuttleparity.diff:234-238`, which has no length check.
   - Fix: fail when `refuseRawRowNames()` is empty.

I found no wrong result, swallowed error or inconsistent failure-path state in the production changes.

I created no throwaway repository.

Tool calls:
- `grep`/`sed` of `internal/shellguard/rows.go` and `internal/shuttleengine/claudeengine/manifest_test.go`: my context lacked how `Rows` adds the refuse row, and the manifest fixture and row loop that the sub-folder row mutates.
