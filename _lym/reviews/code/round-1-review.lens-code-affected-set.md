```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set lens. For each change, find what reads or asserts it outside the diff, and report any member the diff leaves wrong.

**Per change: what reads or asserts it, and whether the diff covers it**

- **`hubs` smallest tile 3×2 → 4×2:** covered.
  - Checked `internal/hubview/layout_test.go` (updated), `docs/hub-view.md` and the panel table in `docs/design/gui/spec.md` (both updated).
  - `internal/hubview/server_test.go:109` and `internal/viewcli/hubs_test.go:116` use 12×3, which still passes.
  - The other 3×2 rows in the spec belong to other panels.
  - An operator's existing `view.yaml` with a 3-wide `hubs` tile is now refused at open. The docs already say a too-small tile is refused, so no doc is left wrong.
- **Shipped `Now` layout (`template.yaml`):** covered. `server_test` now expects tile-0 to be the inbox, and `docs/hub-view.md` gained the line naming the shipped layout.
- **`Waiter.Worktree` and `waiterOf`:**
  - Readers are `gatecli/farmchoice.go` (via `Pool.Waiters`, no field equality), `hubview/gateruns.go`, `priority_test.go` (updated) and `gateslot/doc.go` (updated).
  - Decoding uses plain `yaml.Unmarshal` (`priority.go:264`), so older and newer binaries read each other's tickets. Covered.
- **`runHistory` / `expected` exported as `RunHistory` / `RecentRunHistory` / `Expected`, plus `RunRecord.TierKey`:** the only callers are in `chooser.go`, all updated, and `gateslot/doc.go` is updated. Covered.
- **`landingshed.ReadPullRequestFacts`:** `landingshed` already imports `internal/pullrequest` at the base, so PATTERN-github-auth holds. `viewcli` imports `landingshed`, not `pullrequest`. Covered.
- **`hubview` importing `farmlisten`:** `TestFarmRunRoute` (`internal/farmwire/route_enforcement_test.go`) checks direct `farmwire` importers only, and `hubview` imports none. Covered.
- **`viewcli` importing `lymcwd`:** `viewcli` already imported it at the base (`hubs.go:15`), and PATTERN-cwd-resolution bars only engines. Covered.
- **`dobbyengine.LiveNotices`:** it parses the marker inside the marker's own module, so PATTERN-sole-parsers holds, and the package doc is updated. Covered.
- **Sentence dropped from `dobbyengine/doc.go`:** nothing else carries it; finding 3 below.
- **`OpenMaps` for `view.layouts`:** `configreg_test` `TestLookup` has the new row and `configreg.go` is updated. No doc lists open maps per module. Covered.
- **Config key names (PATTERN-config-key-names):** `docs/hub-view.md` names `beam.halt_chase_min` in full, and no Go message names a key. Covered.
- **PATTERN-autonomy-table:** `haltKind` asks `stopclass.Settle`, and no production code compares a level. Covered.
- **PATTERN-test-speed, tier0 spawns nothing:** `gateruns_test` uses file locks and no exec. Covered.
- **PATTERN-test-stand-ins:** findings 1 and 2.
- **Declared PATTERN changes:** none are declared, so nothing to check.
- **Commit messages:**
  - `viewcli` and `dobbyengine` changes: stated in `d736ee4`.
  - `OpenMaps`: stated in `a94b975`.
  - Dropped doc sentence: stated in `98ee459`.
  - No commit carries a `Pattern-Departure:` or `Loosened-Check:` trailer, and none needs one.

**Findings**

1. **MEDIUM, design.** `internal/hubview/gateruns_test.go:491-497`
   - The test builds the farm queue by hand in the panel's own `farmQueue` type, standing in for `farmlisten`'s state record.
   - PATTERN-test-stand-ins says the fake then simulates that module, and the D6 criterion asks for a listener state record. So `readFarmQueue`'s conversion from that record is never tested: the `Farms[0].Machine` host, `QueueHolder` → `farmEntry` and `ExpectedSeconds`.
   - Evidence: `pattern/PATTERN-test-stand-ins.md:16-23` ("A test never hand-writes another module's state, records…"; "when another module fills the seam in production, the fake simulates that module"); `decision-record.md:102`.
2. **LOW, consistency.** `internal/viewcli/hubs_test.go:150-166`, `seedHaltedRun`
   - It writes shed's `status.json` (`shedengine.Status`) by hand through `state.WriteJSON`, including `HaltFacts` that sheddriver's `recordHalt` normally computes.
   - The rule asks for the module's own writer. `shedengine` exports none, and other tests (`beamcli` and others) do the same, so this follows the repository's existing practice rather than its rule.
   - Evidence: `pattern/PATTERN-test-stand-ins.md:21-23`; `internal/sheddriver/stopidentity.go` `recordHalt`.
3. **LOW, consistency.** `internal/dobbyengine/doc.go:3`
   - The sentence "Its caller tells it every path it touches." is dropped only to meet the file-length cap.
   - It is still true; the new `LiveNotices` takes its path from the caller. It states the engine side of PATTERN-cwd-resolution's "engines get absolute paths", so the package doc now loses that invariant.
   - Evidence: diff `004-internal-dobbyengine.diff:8`; `PATTERN.md` entry PATTERN-cwd-resolution.

**Tool calls**

1. Grep for the old 3×2 and 12×3 sizes, `Waiter` literals, `Waiters()` callers and the dropped sentence: needed to check the affected set beyond the diff.
2. Grep for import-boundary tests touching `viewcli`, `farmlisten` and `pullrequest`: the manifest lacked the enforcement tests.
3. Read `farmwire/route_enforcement_test.go` and the `lymcwd` rule, and checked that `viewcli` imported `lymcwd` at the base: needed to judge the new imports.
4. Grep for how `gateslot` decodes waiters, docs on queue tickets, and the tier0 rule in PATTERN-test-speed: needed for record tolerance and the test-tier rule.

I created no throwaway repository.
