```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. For each change in the diff, I traced everything that calls, reads or asserts it, and checked whether that use is still right.

**What each change affects**

- **`farmwire.RunResult.ExtraToolchains`** (the new field, JSON key `extra_toolchains,omitempty`):
  - Covered: the field-tag list in `internal/farmwire/pairing_test.go:202-206`, and the `farmwire/doc.go` sentence at line 103.
  - Covered: the listener's relay decodes and re-encodes the whole `RunResult` with the same type (`internal/farmlisten/relay.go:262-266`), so the field reaches the gate call.
  - Covered: no test compares a whole `RunResult` value, so no expected value went stale. The only `RunResult` literal in tests is a fake reply with `Started: true` (`internal/farmlisten/run_test.go:101`).
- **`ProtocolVersion` 12→13:**
  - Covered: every other user reads the constant symbolically (gateslot, farmlisten, farmserve and their tests). `provision_frames_test.go:30` uses `ProtocolVersion - 1`.
  - Covered: no doc under `docs/` or `pattern/` quotes 12.
- **The farm runner filling `result.ExtraToolchains`:** its one reader is `runFarmAttempt` at `farmattempt.go:755`. Covered.
- **`tierResult.farmExtraToolchains`:**
  - Covered: written at `farmattempt.go:755` and read at `farmroute.go:413` and `farmroute_test.go:315`.
  - Covered: the budget re-run's result comes from `runFarmAttempt` as well (`farmroute.go:449`). That result is not passed to `failOnCarriedToolSkips` either before or after this diff, so its reach is unchanged.
- **`farmDependencies` now returning two values:** its callers are `farmchoice.go:95` and `farmchoice_test.go:378`, both updated. Covered.
- **`placement.toolchains` removed and `runFarm` losing its `toolchains` parameter:** a search finds no other reference to either. Covered.
- **`farmPrograms` now taking `[]farmwire.Toolchain`:** its callers are `farmroute.go:413` and `farmroute_test.go:315`. Covered.
- **The failing line's text** ("whose run had … on PATH" and the new way forward):
  - Covered: the test expectations in `farmroute_test.go` were updated.
  - Covered: nothing else greps for the old "runs carry" or "farm listener could not read" wording.
- **The carried-program rule as the docs state it:**
  - Covered: `docs/gate-farm.md:309-312` and `farmdoc.go:229-231` were updated.
  - Not affected: `docs/overview.md:1242-1245`, `docs/typescript-hub.md:266`, `docs/python-hub.md:200` and `docs/languages.md:115` describe what a run gets, not which skips fail a pass.
- **PATTERN rules:**
  - Covered: PATTERN-gate-farm limits what goes to the farm. The new field travels back, and no clause of the background (`pattern/PATTERN-gate-farm.md`) covers results.
  - No PATTERN changes are declared this round, so nothing needs to land.
- **Commit messages:** no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailers. The fix commit ("restore the space after 'had'") only fixes test strings to match the code's line, and departs from nothing.

**Findings**

None. Every caller, test, doc and rule document that reads or asserts a changed symbol, output or key either was updated in the diff or is not affected by the change.

I created no throwaway repositories.

Tool calls:
1. Searched for stale copies of the old line text, `placed.toolchains`, `farmDependencies` callers and lock-based wording, plus `RunResult` mentions in docs and pattern files. My context had not searched beyond the files the diff touched.
2. Searched docs for `gate.farm.toolchains` and read `docs/typescript-hub.md:290-310`, to find docs that describe the carried-toolchain rule.
3. Read `docs/overview.md:1238-1250`, `docs/typescript-hub.md:262-272` and `docs/python-hub.md:196-204`, and searched for the skip-fails-a-run wording, to check those descriptions for staleness.
4. Searched farmserve, farmlisten and farmkit tests for whole-value `RunResult` comparisons that the new field could break.
