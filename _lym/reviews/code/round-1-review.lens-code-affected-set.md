```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set lens. For each change in the diff, find what calls, reads, asserts or describes it, and report any member the diff leaves wrong.

**Per change, the set found and whether it is covered**

1. **`gateslot.AdoptGateKey` removed.** Its users were `adoptcli/check.go`, `gatecli/budget.go`, `budget_test.go`, `beamcli/dobbyprime.go` and `gateslot/tiers.go` `goReadGates`. All are in the diff and use a `"adopt"` literal or drop the key. A grep finds no other reference. Covered.
2. **`Deps.UpkeepCalls` becomes `UpkeepCall`, and the stencil marker `upkeep_calls` becomes `upkeep_call`.** Users: `dobbyengine/loop.go`, `tidy.go`, `tidy_test.go` (both the table test and `TestTidyPrompt`), `doc.go`, `beamcli/dobbydeps.go`, `dobbyprime.go`, `dobbydeps_integration_test.go`, and both board-tidy stencils. A grep finds no leftover `UpkeepCalls` or `upkeep_calls`. Covered.
3. **`--tier0-base` flag, `Tier0BaseFlag`, `Tier0BaseCall`, `Tier0BaseApplies` and `Tier0BaseShares` restored.** Users: `gatecli` `cli.go`, `run.go` (refusals), `detachfront.go` (words), `scope.go`, `scopekind.go`, `budget.go` and `doc.go`, plus `template.yaml`, `PATTERN-gate-slot.md`, `PATTERN-test-speed.md` and `landingshed/doc.go`. Tests: `cli_test`, `detachfront_test`, `scopes_integration_test` and `gatecore/scope_test`. Covered. Everything outside `finalize.go`/`finalize_narrowing.go` matches the state before 5199821a0, plus the later `darn-guards` and Slack work (`git diff 5199821a0^ HEAD`).
4. **`verifytree.PassesOnTree` and landingshed `treePasses`/`passedByAnotherCall` restored.** Users: `verifygate.go`, `finalize_narrowing.go`, `verifytree/doc.go`, `verify_integration_test.go` and `verifygate_integration_test.go`. Covered.
5. **Board-tidy upkeep reduced to the single `upkeep` call, with the `adopt` stand-in dropped.** Users: both stencils, `dobbyengine/doc.go`, the `PATTERN-test-speed.md` key table (the `adopt` row is restored to `adopt check` only) and the `upkeep` bullet at `pattern/PATTERN-test-speed.md:190-199`, which is unchanged and correct. Covered.
6. **Farm-rig `//lym:only` markers lose `upkeep`.** Users: four tests in `gatecli`, `PATTERN-test-speed.md`'s farm-rig bullet, the commit message and the summary. The two prose claims are not borne out; see finding 1.
7. **Budget droppable notice narrowed to a whole finalize call.** Users: `budget.go`, `budget_test.go` (the adopt row removed), `budgetrecord.go`, `report.go`, `template.yaml`, `gatecli/doc.go` and `PATTERN-test-speed.md`. Covered.
8. **`finalize.go` split into `finalize_narrowing.go`.** Users: the ratchet entry in `cmd/lym/filelength_test.go` (lowered to 1621) and `landingshed/doc.go`. Covered.
9. **Run-time savings study preamble and index entry updated (rank 2 declined).** Users: `docs/research/README.md` and the study's yaml preamble, as `PATTERN-research-preamble` requires. Covered.
10. **Declared PATTERN changes.** The directive declares none, so there is nothing to check.

**Findings**

1. **MEDIUM — consistency.** Location: `_lym/landing/summary.md` ("Check by hand"/"What changes" farm-rig bullet), commit aff5e5bf message, and the farm-rig bullet in `pattern/PATTERN-test-speed.md`.
   - **Claim:** the summary and commit message say the farm rig tests drop `upkeep` "since every landing runs them again". The new PATTERN text says "A break of the farm path still stops at landing".
   - **Why it fails:** the restored narrowing still runs every Finalize tier over the diff when the merge-in brought no parent commits and another call passed the tree (`internal/landingshed/finalize_narrowing.go:32-36`). The hub's `finalize` key lists tiers 0, 1, 2 and 4 (`_bolt/_lym/config/gate.yaml:67`), and the rigs are tier1 tests in `internal/gatecli`. On such a landing they run only when the change reaches `internal/gatecli`.
   - **Effect:** the `upkeep` marker is gone, so on those landings nothing runs the rigs over the whole tree.
   - **Evidence:** `finalize_narrowing.go:32-36`, `gate.yaml:61-67`, diff 007 hunks at `farmrun_integration_linux_test.go:462,676,718` and `farmpython_integration_linux_test.go:208`.
   - **Fix:** either word the claim as "every landing that runs tier1 whole", or make it true by removing the `--diff` path at tiers 1 and 2. That second option ties to the handler's question about the restored `--diff` path.

No other member of the affected set is left wrong.

Tool calls:
- A grep of the whole tree for the restored symbols, board-tidy/adopt/upkeep wording, `"adopt"` literals and overview `upkeep` mentions. My context had no search beyond the reverted symbols.
- Reads of `pattern/PATTERN-test-speed.md:190-205`, the `PATTERN.md` entries, and `--diff`/`--tier0-base`/upkeep lines in `gatecli/doc.go`. The upkeep bullet and the doc's other narrowing mentions were outside the diff hunks.

No throwaway repositories created.
