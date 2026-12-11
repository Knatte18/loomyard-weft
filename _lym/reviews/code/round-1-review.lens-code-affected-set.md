```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens. For each change in the diff, find what reads, calls or describes it, and flag each member the diff leaves wrong.

**Per change: the affected set, and whether the diff covers it**

1. **`--tier0-base` flag removed, with `Tier0BaseCall` and the `Tier0Base*` code in gatecore.**
   - Covered: gatecli's flags, refusals, words, doc and tests; `template.yaml`; `PATTERN-gate-slot.md`; `PATTERN-test-speed.md`:163.
   - Covered: the landingshed doc, its code and its integration test.
   - Nothing in code, docs or stencils still names it. The two leftovers are in `docs/research`: `lens-fan-overlap/items.tsv` and `run-time-savings-study.md`:132. Both are historical, and the preamble rule says the rest of a report stays as it was.
2. **`verifytree.PassesOnTree`, the `treePasses` seam and `passedByAnotherCall` removed.**
   - Covered: the verifytree doc and test, and landingshed.
   - `HeadTree` still has callers outside tests.
3. **Finalize narrows every tier with `--diff`.**
   - Covered: the landingshed doc and `finalize.go` doc, gatecli `doc.go`, `PATTERN-gate-slot.md` and `template.yaml`.
   - Not covered: the `//lym:only parent-align finalize` farm-rig section of `PATTERN-test-speed.md` (F1).
4. **`UpkeepCall` becomes `UpkeepCalls`, and the stencil marker `upkeep_call` becomes `upkeep_calls`.**
   - Covered: dobbyengine loop, tidy and doc; beamcli `dobbydeps.go` and `dobbyprime.go`; their tests; the upkeep fragment.
   - Neither the old name nor the old marker is left anywhere.
   - Not covered: the comment in the no-upkeep fragment (F4) and the upkeep fragment's own wording (F5).
5. **The board tidy also runs the `adopt` key.**
   - Covered: `PATTERN-gate-slot.md`:139.
   - Not covered: the key table in `PATTERN-test-speed.md` (F3).
6. **The droppable-exemption notice now also fires on `adopt` calls.**
   - Covered: `budget.go`, its test row and `template.yaml`:10.
   - Not covered: four other descriptions of the notice (F2).
7. **`gateslot.AdoptGateKey` names the `adopt` key.**
   - Covered: `adoptcli/check.go` and `goReadGates`.
   - The other `adopt` literals are hold kinds, roles or test fixtures, not the gate key.
8. **The file-length ratchet entry for `finalize.go` drops to 1669.** That matches `wc -l`, so it is covered.
9. **Declared PATTERN changes:** the directive declares none, so there is nothing to check.
10. **Commit messages:** no commit carries a `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer, and none needs one. The tests the diff removes test code it removes.

**Findings**

- **F1 — BLOCKING — design — `pattern/PATTERN-test-speed.md`:177-179**
  - **The problem:** this section is now false. It says "A break of the farm path still stops at landing". The farm-rig tests in `internal/gatecli` carry `//lym:only parent-align finalize` and no `//lym:guard`. A narrowed Finalize call now runs them only when the change reaches gatecli through the import graph. The board tidy's `adopt` call skips them because of the marker.
  - **Concrete case:** a change to `farmserve` or `cmd/lymfarm` alone lands without the farm-rig tests, and no scheduled call ever runs them.
    - `go list -deps -test ./internal/gatecli` shows no `farmserve` and no `cmd/lymfarm`.
    - impactset widens only for the `cmd/lym` binary (`impactset/doc.go`:24-27).
  - **The change description is wrong too:** it says the finalize-only tests "keep running at landing, through the guard step of every narrowed call". That holds only for the `cmd/lym` guards. `grep -c //lym:guard` gives 0 for both farm-rig test files.
  - **Evidence:** `internal/gatecli/farmrun_integration_linux_test.go`:462, :676 and :718; `farmpython_integration_linux_test.go`:208; `_lym/landing/summary.md` Design decisions, the bullet on the `adopt` key.
- **F2 — LOW — consistency — `internal/gatecli/report.go`:51**
  - **The problem:** four places still say only a whole `finalize` call raises the droppable notice. `budget.go`:410 now raises it on a whole `adopt` call too, and `template.yaml`:10 was updated to say so.
  - **Stale places:**
    - `report.go`:51, the help text: "a whole-tree finalize call measured"
    - `internal/gatecli/doc.go`:661
    - `internal/gateslot/budgetrecord.go`:44: "a whole Finalize call"
    - `pattern/PATTERN-test-speed.md`:314
- **F3 — LOW — consistency — `pattern/PATTERN-test-speed.md`:58**
  - **The problem:** the key-to-caller table lists only `lym adopt check` for `adopt`. The board-tidy agent on the main branch now runs that key too (`beamcli/dobbyprime.go` `hubUpkeepCalls`; `PATTERN-gate-slot.md`:139).
- **F4 — LOW — consistency — `contracts/stencils/beam/beam-fragment-board-tidy-no-upkeep.md`:2**
  - **The problem:** its comment says the prime gets this fragment "in a hub whose gate config cannot find the marked tests". The prime now gets it only when the config has no Go extras and declares no tier. A non-Go hub with tiers gets the `adopt` call instead.
  - **Evidence:** `dobbyprime.go` `hubUpkeepCalls`; `dobbyengine/doc.go`:596-597.
- **F5 — LOW — consistency — `contracts/stencils/beam/beam-fragment-board-tidy-upkeep.md`:8**
  - **The problem:** the line "One runs the tests that need not stop a task; one runs the whole tree" assumes two calls. Often only one renders:
    - a non-Go hub with tiers gets only `adopt`;
    - a Go-extras hub with no tier gets only `upkeep`.
  - In either case the prompt describes a call the agent was not given.
  - **Evidence:** `dobbyprime.go` `hubUpkeepCalls` adds each key on its own condition.

No throwaway repositories were created.

Tool calls:
1. Grepped for leftover readers of `upkeep_call`, `UpkeepCall`, the droppable notice and `"adopt"` literals. The reading manifest had no search covering them.
2. Grepped for every description of the droppable notice and for the upkeep and board-tidy rules in the PATTERN files, and listed the tidy stencils. The manifest covered neither.
3. Read the spans that grep found: the `PATTERN-test-speed.md` table, upkeep and budget lines; `budgetrecord.go`; gatecli `doc.go`; the no-upkeep fragment. They were not in context.
