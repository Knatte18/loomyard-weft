```yaml
lens: code-affected-set
outcome: reported
```

Task: the affected-set lens. For each change in the diff, I list who calls, reads or asserts it, and whether the diff leaves it right.

**Affected set per change**

1. **`selectTests` / `goTestSelection`** (whole test paths instead of top-level names). Covered.
   - Only the go-json kind sets it, and its one caller is `skippedTestsRun`. The junit and vstest kinds have none and still rerun whole.
   - `farmdoc.go`, `docs/gate-farm.md` and the test's `wantLocalRuns` all follow. The form also matches the stencil line `gatefix-body-card.md:41`.
2. **`counter.Outcomes`** (new interface method). Covered: all three counters implement it, and `finishTierRun` is its only caller.
3. **`RunRecord.FarmSkips`, `SkippedRerun.Start` and `End`**. Covered.
   - Readers are `report.go`, the hub view, `driftengine` history and the chooser. The fields are additive, and `ReadRunRecords` ignores unknown keys.
   - `report --help`, `doc.go`, `farmdoc.go`, `docs/gate-farm.md` and `report_test.go` are updated.
4. **A local slot wait or hold that overlaps the same tier's farm run** (new behaviour).
   - `gateslot.ReadWaits` readers, `lym gate status` and `loomcli`'s `gateWaiting`: not covered, finding 2.
   - `hubview.gateRows`: folds the local holder into the farm's row for the same worktree and tier, so nothing shows twice. Covered.
   - Detached-runner phases: silenced by `request.phase = nil`. Covered.
   - `dobbyengine` gate holds: the same kind of local hold existed before. Covered.
5. **Local tests that run while the call still uses the worktree** (new behaviour).
   - First farm attempt: starts only after `Write` returns. Covered.
   - Budget re-run on this machine: waits for the local run, so `hostBusyShare`'s "runs no command of its own" still holds. Covered.
   - Budget re-run on the farm: not covered, finding 1.
6. **Farm-skipped tests start before the farm run has passed**.
   - `farmroute.go`, the skip part of `farmdoc.go` and `docs/gate-farm.md:796-802`: covered.
   - The "what still runs here" lists for a `finalize` call: not covered, finding 3.
7. **Moved functions and changed messages** (`failOnCarriedToolSkips` and others; the failing-cause line). Covered: `farmroute_test.go` still calls them with the same signatures, and no test, doc or stencil I searched quotes the old cause text.
8. **`//lym:only darn-write` on `TestTypingLag`**. Covered.
   - The hub's `darn-write` key lists tiers 0, 1 and 5, so no gate key's call runs this tier2 test. `TestPollingAgainstControlMode` uses the same marker and wording.
   - `docs/research/README.md:479` stays right.
9. **Rules and commits**. No PATTERN change is declared, and none is forced: a search of `PATTERN.md` and `pattern/` found no text on the skipped-test rerun. No stencil is changed. Neither commit carries a departure trailer, and I found no departure that needs one.

**Findings**

1. **LOW, design**, `internal/gatecli/farmroute.go:385`
   - Summary: the farm budget re-run reads and sends the worktree while the local run beside the attempt may still be running tests in it.
   - Evidence: `releaseForLocal` (lines 381-384) waits for the local run only when the re-run falls back to this machine. On the farm path, `rerunOnFarm` (line 491) calls `runFarmAttempt` again with the plain `tree`, which runs `Identity`, `Delta` and `Write` over the worktree.
   - This breaks the reason the change description gives for the start point: "its tests cannot change files while they are being read".
   - Effect: a file a local test creates or removes in the tree can travel to the farm or break the send. It needs a package over budget and a test that writes in the tree.
   - Fix: wait for the local run before the re-run sends the tree, or limit the claim to the first send.

2. **LOW, consistency**, `internal/gatecli/farmbeside.go:120` (the request copy in `besideFarm`)
   - Summary: with a full local pool, status output says the tier waits for a slot while it is running on the farm.
   - Evidence: the local run goes through `acquireSlot` (`run.go:890`), which writes a wait record with the tier's own site label and no host.
   - `gatecore/status.go:45-51` shows a record without a host as a wait on this machine. `loomcli/reviewstatus.go:82-101` prints "`<site>` waiting for a gate slot".
   - Before the change, this wait came only after the farm part had ended.
   - Fix: give the local run's wait a site label that says it is for the tests the farm skips.

3. **NIT, consistency**, `internal/gatecli/farmdoc.go:274` and `docs/gate-farm.md:780`
   - Summary: both lists of what a `finalize` call still runs on this machine name only "the skipped tests of a passing farm run".
   - Evidence: `farmroute.go:319` and `:342` now start the expected tests here before the farm run has an outcome, also when it later fails.
   - Fix: name the tests the farm is expected to skip in both sentences.

**Tool calls** (5 of 6; no throwaway repository created)
1. Typing-study references, the hub's `gate.yaml` keys and the sibling probe test: the context lacked which keys run tier2.
2. Callers of `ReadWaits`, `Holders`, `Outcomes` and `ToolSkips`, plus skip wording in docs, patterns and stencils: the manifest held no such search.
3. The live-farm test's use of `fallbackCases`, `status.go` and `detachwait.go`: consumers one hop out.
4. `reviewstatus.go`, `driftengine/spawn.go`, `hubview/gateruns.go`, `dobbyengine`, the rest of the farm docs and the `-p` bench study: readers found by call 2.
5. Slot wording in the `gateslot` and `gatecli` docs, and `gatecore/status.go`: how a wait record is shown.
