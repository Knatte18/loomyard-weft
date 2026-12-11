```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced the diff's changes to the board entry's goal points. The record has no `Added after Discussion` entries.

**Decisions (board entry `## Goal`)**
- **G1.** Finalize runs every tier over the whole tree at each landing, so a failure the reach analysis misses stops the landing.
- **G2.** Revert 5199821a0's narrowing in `internal/landingshed`, `gatecli`, `gatecore`, `gateslot`, `verifytree` and the patterns, so tiers 1 and 2 run whole and tier 0 narrows as it did before.
- **G3.** Keep the board-tidy upkeep step only where it does not stand in for the landing gate, and drop the stand-in.
- **G4.** Keep the work done on top of 5199821a0, and settle conflicts in its favour.

**Changes → decision**
- **C1.** `internal/landingshed` restores `passedByAnotherCall`, `tier0Base`, `treePasses` and `narrowedGate` in `finalize.go`, the new `finalize_narrowing.go`, `verifygate.go`, `doc.go` and `verifygate_integration_test.go`. Traces to G2, but G1 is only partly built (finding 1).
- **C2.** The `--tier0-base` flag, its refusals, `tier0BaseScope`, `Tier0BaseApplies`, `Tier0BaseShares`, `Tier0BaseFlag`, `Tier0BaseCall` and `verifytree.PassesOnTree` return, with their tests, in `gatecli`, `gatecore`, `gateslot` and `verifytree`. Traces to G2.
- **C3.** `gateslot.AdoptGateKey` is removed; `adoptcli/check.go` and `goReadGates` go back to the `"adopt"` literal. Traces to G3 (it drops the stand-in's constant) and restores the pre-5199821a0 state.
- **C4.** The budget's `droppable` and its test row, `report.go`, `budgetrecord.go` and the template budget comment go back to finalize-only. Forced by C2 and C3.
- **C5.** `UpkeepCalls` becomes `UpkeepCall` in `dobbyengine` (`loop.go`, `tidy.go`, `doc.go`, `tidy_test.go`), `beamcli` (`dobbyprime.go`, `dobbydeps.go` and its test) and the two board-tidy stencils. Traces to G3.
- **C6.** The farm-rig tests lose the `upkeep` key from their `//lym:only` marker. Traces to G3: `git log -S` shows 5199821a0 added that marker.
- **C7.** `pattern/PATTERN-gate-slot.md`, `pattern/PATTERN-test-speed.md`, `gatecli/doc.go`, `scopekind.go` and the template's gates comment. Traces to G2, plus edits forced by C1 to C6.
- **C8.** The `filelength_test.go` ratchet entry for `finalize.go` drops 1669 → 1621. Forced by C1 and `PATTERN-file-length`.
- **C9.** The `docs/research/run-time-savings-study.md` preamble and its README index entry now record rank 2 as declined. Forced by `PATTERN-research-preamble`, since the change declines that study's rank 2.

**Decisions → changes**
- **G1:** C1 only in part. The up-to-date `--diff` path still narrows every tier.
- **G2:** C1, C2, C4, C7.
- **G3:** C3, C5, C6.
- **G4:** kept. `git diff 5199821a0^ HEAD` over 5199821a0's files differs only by later work: the `darn-guards` text in `template.yaml` and both patterns, the `dobbydeps.go` Slack `RelayPosts` wiring, the dobbyengine knock-off doc, the ratchet entries of other files, and the moved narrowing code.

No change is unrequested scope.

**Findings**

1. **BLOCKING · scope**
   - **Location:** `internal/landingshed/finalize_narrowing.go:29-36`
   - **Summary:** G1 and G2's "tiers 1 and 2 run over the whole tree again" are not fully built. The restored `fz.mergedUpToDate` branch sets `gate.overDiff`, so every tier of the finalize key runs over the diff from the merge base when the merge-in brought no parent commits and another call passed the tree. In this hub that call can be the darn-write verify, scope `own`, tiers 0 and 1. Finalize then runs tiers 1, 2 and 4 narrowed and never runs tier 2 whole, so a break the reach analysis misses can land.
   - **Ambiguity:** the entry's "as before 5199821a0" supports keeping the branch; its explicit "tiers 1 and 2 run over the whole tree" and "every tier over the whole tree at each landing" do not. The commit has no `Pattern-Departure:` trailer, and the summary does not name this as a departure. The fix is either to drop the `overDiff` branch, or for the parent to rule that the pre-5199821a0 up-to-date path stays.
   - **Evidence:**
     - `finalize_narrowing.go:32-36` (`gate.overDiff = gate.keyRunsWhole(...) && gate.passedByAnotherCall(...) && ...`)
     - `verifygate.go`, `passedByAnotherCall`, which accepts any other key's command
     - `_bolt/_lym/config/gate.yaml:67`, `finalize: {tiers: [0, 1, 2, 4], scope: all}`
     - `gate.yaml:69`, `darn-write: {tiers: [0, 1], scope: own}`
     - The board entry's `## Change` paragraph
     - The 5199821a0 commit message: "Before, only a merge-in that brought no parent commits onto a tree another verify had passed narrowed the call."

Outside this lens: `internal/adoptcli/check.go:51` goes back to a bare `"adopt"` literal, while `goReadGates` also spells `"adopt"`. That may run against `PATTERN-code-conventions` ("one named constant"), which is for the affected-set lens or you to judge.

Tool calls: 1
- `git show --name-only 5199821a0` filtered to the gatecli, gateslot and landingshed files, and `git log -S'parent-align finalize upkeep'`. My context held only the truncated stat of 5199821a0, so I had to check that the farm-rig `upkeep` marker (C6) came from that commit.

No throwaway repositories were created.
