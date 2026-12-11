```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced the diff's changes to the record's Goal points and its `Added after Discussion` entry. The lens found nothing.

**Decisions**
- **G1:** Goal "Narrow tiers 1 and 2 to the task diff and its dependents". This covers narrowing Finalize's tiers 1 and 2 to the task's diff from its merge base plus dependents, keeping the refusals that force a whole run (beam landing, high-risk path, untrusted file), and running the whole tree on a schedule.
- **G2:** Goal "Write the change description while Finalize merges and gates", which means starting Describe when Finalize starts.
- **A1:** Added after Discussion (parent, 2026-12-11), "Narrow the tiers only; Describe beside Finalize goes back to its own note". It removes G2 from this run.

**Per change**
- **C1:** Finalize narrows every tier with `--diff` whenever the key has scope all and the change trusts narrowing. The beam-landing, no-merge-base, high-risk and untrusted refusals stay, and the fixer and fix review verify with the narrowed call (`internal/landingshed/finalize.go` `gateAndFix`, `verifygate.go`). Traces to G1.
- **C2:** Removes the `--tier0-base` flag, its refusals, `gatecli.tier0BaseScope`, gatecore's `Tier0BaseApplies`/`Tier0BaseFacts`/`Tier0BaseShares`, `gateslot.Tier0BaseFlag`/`Tier0BaseCall`, and their tests (`internal/gatecli/*`, `internal/gatecore/scope*.go`, `internal/gateslot/tiers.go`). Forced by C1: Finalize was the only caller. Left in place, the code would break PATTERN-test-only-code (every function reachable from a `main` package) and code-quality's rule to delete unused code.
- **C3:** Removes `verifytree.PassesOnTree`, the `treePasses` seam, `passedByAnotherCall`, and their assertions and doc lines (`internal/verifytree/*`, `verifygate.go`, `verifygate_integration_test.go`). Forced by C1, which drops the "another verify passed this tree" condition that was their only reader.
- **C4:** The prime's dobby renders a list of upkeep calls: the upkeep key, plus the adopt key's whole-tree call once the hub declares a tier. This touches `Deps.UpkeepCalls`, `TidyPrompt`, the upkeep stencil and the beamcli wiring, with tests (`internal/dobbyengine/*`, `internal/beamcli/dobbyprime.go`, `dobbydeps*.go`, `contracts/stencils/beam/beam-fragment-board-tidy-upkeep.md`). Traces to G1's "run the whole tree on a schedule instead".
- **C5:** Adds the `gateslot.AdoptGateKey` constant, used in `goReadGates` and by `adoptcli/check.go`'s `checkGateKey`. Forced by C4, which adds a second Go reader of the `adopt` key. PATTERN-code-conventions wants a name that can go stale held in one named constant.
- **C6:** The budget droppable notice now also fires on a whole `adopt` call, with a new budget_test row and template comment (`internal/gatecli/budget.go`, `budget_test.go`, `gateslot/template.yaml` line 907). Forced by C1/C4: that notice fired only on a whole finalize call, which C1 makes rare. Moving it to the scheduled whole-tree call keeps existing behaviour alive rather than adding a new feature.
- **C7:** Updates the docs and rule documents that describe the narrowing: `landingshed/doc.go`, `gatecli/doc.go`, `gatecli/scopekind.go`, `gatecli/scope.go` comments, `gateslot/template.yaml` lines 916 and 925, `pattern/PATTERN-gate-slot.md`, `pattern/PATTERN-test-speed.md`. Forced by C1–C4.
- **C8:** Sets the study's preamble and index entry to `acted-on` for rank 2 (`docs/research/run-time-savings-study.md`, `docs/research/README.md`). Forced by C1/C4 under PATTERN-research-preamble.
- **C9:** Lowers the file-length ratchet entry for `finalize.go` from 1682 to 1669; `wc -l` reads 1669 (`cmd/lym/filelength_test.go`). Forced by C1 under PATTERN-file-length.
- **C10:** Commit 9fccb975, "Format the changed source files". Forced by C1–C9 (formatting only).

**Per decision**
- **G1:** built by C1, which narrows the tiers and keeps the refusals, and C4, which adds the schedule. C2, C3 and C5–C9 are the edits those two force.
- **G2:** no change builds it, and A1 removes it from scope. The diff leaves Describe, the darn recipe's row order, and Finalize's read of the change description (`finalize.go:324-407`) untouched, so nothing is missing for scope.
- **A1:** built by leaving G2 out. The diff narrows the tiers only.

**Findings**

None. Every change traces to G1 or is an edit a traced change forces, and no decision in scope is left unbuilt. No commit in the range carries a `Pattern-Departure:` trailer, and none is needed.

On focus entry 3: the diff does not touch Describe or the darn recipe. The gatecli/gatecore removals trace through C2 and C3 (forced by C1), and the dobbyengine/beamcli changes trace through C4 (G1's schedule).

Tool calls: none. No throwaway repository was created.
