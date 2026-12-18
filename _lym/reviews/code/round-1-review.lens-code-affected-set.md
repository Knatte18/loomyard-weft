```yaml
lens: code-affected-set
outcome: reported
```

Task: run the code-affected-set lens. For each change in the diff, list what reads or depends on it, and report each dependent the diff leaves wrong.

**Per change, the affected set found:**
- **D2 copy helper (`copyHubTemplate`, `smoke_helpers_test.go:399-405`):** every `hubforge.Copy*` call in `internal/loomcli`, tier2 and tmux-tier files included. The only direct call left is inside the helper itself (`smoke_helpers_test.go:402`). Covered.
- **Removed or renamed registrations and helpers:**
  - Registrations: `wiredPairRegistration`, `flowHubRegistration`, `providerlessPairRegistration`, `newQueueTemplate`, `awaitHubRegistration`, `readsPairHubRegistration`, `readsBeamLandingRegistration`, `recordsBeamPairsRegistration`, `wiringBeamRegistration`, `wiringTreeScopeRegistration`, `historyPawlRegistration`, `pusherPrePushRegistration`, `wiringBackendPairShape`.
  - Helpers: `pawlRecheckLines`, `refusalWays`, `beamUpWarningLine`, `sketchRefusedNotice`.
  - Template keys: `loomcli-await-hub`, `loomcli-wired-pair`, `loomcli-flow-hub`.
  - Test names: `TestReadsFamily_LandingSeamsOverABeamHub`, `TestWiring_DarnTreeScopeClassifiesAtEachCall`, `TestParentPush_DroppedAndUnrecorded…`, `TestParentPush_LandedRunsOwnedElsewhere…`.

  A repo-wide search of `.go`, `.md` and `.yaml` files finds no reference left. Covered.
- **Cleanup wait now on a ticker (`smoke_helpers_test.go:446-449`):** its pinning test `fixtureprocesses_integration_linux_test.go:53` calls the function with its own patience and asserts nothing about the sleep. Covered.
- **New `internal/loomcore` files:** checked against PATTERN-leaf-packages, whose `internal/loomcore` entry allows the standard library only and no I/O. `aheadreads.go` adds `encoding/json`, which is standard library. Covered.
- **File-length ratchet (`cmd/lym/filelength_test.go`):** `wiring.go` is 1611 lines and `landingdeps.go` 1166, and both entries match. Covered.
- **Moved loomcore functions:** each has its production call site in the four wiring files (`aheadwiring.go`, `landingdeps.go`, `pawlwiring.go`, `wiring.go`), as the diff shows, so PATTERN-test-only-code holds. Covered.
- **`export_test.go` and `builderbudget_test.go`:** both are unchanged and no removed symbol is referenced in them. Covered.
- **Research studies the change acts on:**
  - `docs/research/test-git-call-sources.md` leaves `internal/loomcli` out (line 17). Not affected.
  - `docs/research/speed/test-speed-deep-analysis-2026-12-10/report.md` is not updated. The decision record's D2, D3 and D5 rationales rest on this study (decision-record lines 69, 84, 112), so the change acts on it. Not covered; see the finding below.
- **Commit messages:** the range carries no trailers at all — no `Pattern-Departure:`, no `Loosened-Check:`. No commit claims a departure from a PATTERN entry. Nothing to judge.

**Findings:**

1. **BLOCKING · consistency** · `docs/research/speed/test-speed-deep-analysis-2026-12-10/report.md:3-30` and `docs/research/README.md:571-572`
   The change acts on the 2026-12-10 study but updates neither the report's preamble nor its index entry, as PATTERN-research-preamble requires.
   - Rule: `pattern/PATTERN-research-preamble.md` says "A change that acts on a study … updates the report's preamble and its index entry in the same change".
   - Evidence: the record cites this study as the rationale for D2, D3 and D5 (`_lym/discussion/decision-record.md:69,84,112`).
   - Some of the outcome text is now false after this diff:
     - It says "The parent push flow became four parallel flows over copies of the four-pair template"; the diff leaves two flows (`parentpush_integration_test.go` header).
     - It says "the single-seam tests share hubs … over registered templates" of family shape; the family templates are folded into one per hub shape.
   - The outcome needs to state the new flows, the moved wiring rules and the figures in the change description.

**Tool calls:**
1. Grepped `internal/loomcli` for `hubforge.Copy*` calls and the repo for removed names — the manifest held neither search.
2. Read the PATTERN-leaf-packages `internal/loomcore` entry, the `wiringfamily_serial_test.go` header, `builderbudget_test.go`, the fixture-process pin test, and listed the research docs naming loomcli — the manifest did not cover the dependents outside the diff.
3. Read `pattern/PATTERN-research-preamble.md`, the 2026-12-10 report's preamble and its index entry — needed to judge the study update.
4. Read the `test-git-call-sources.md` preamble and its loomcli lines, and grepped the decision record for its study citations — needed to decide which study the change acts on.

No throwaway repository was created.
