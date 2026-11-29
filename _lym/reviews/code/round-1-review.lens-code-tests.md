```yaml
lens: code-tests
outcome: reported
```

Task: the code-tests lens. For each behaviour the diff adds or changes, name the test row that pins it, or none.

**Per-behaviour list**

| Behaviour | Pinning test |
|---|---|
| `decideDrive` board-claim rows (within bound syncs and re-steps; past bound hands back; no `BoardSync` goes to the tackler) | `TestDecideDrive` rows "a refused board claim …" |
| `decideDrive` agent-failure rows (agent-start, strand-lost, fixer-fork, session-timeout cause), within and past the bound | `TestDecideDrive` rows; `TestGoDriver_BoundedRowsSettleOnceThenHandBack` |
| `decideDrive` budget row, within the bound (envelope and status-built) and past it | `TestDecideDrive` "budget halt … within the table's bound resumes"; `TestGoDriver_Settle` "a budget halt past the table's bound …"; `TestGoDriver_BoundedRowsSettleOnceThenHandBack` |
| `decideDrive` gate-attempts row, within and past the bound, and the hand-over ordering | `TestDecideDrive` rows, "a gate-attempts Stuck on a changed build hands over" |
| `lymClassOf` exclusion of a precondition halt | `TestDecideDrive` "a precondition halt whose newest entry names a cause still hands back" |
| `lymClassOf` exclusion of a landing (`HandBack`) halt that carries a cause | none (LOW, not raised) |
| Rows read no class from message text | `TestDecideDrive` two look-alike rows: gate text, never-ready text. None for session-timeout, strand, fixer or claim text (see finding 6) |
| `haltCause` reading the stop's own entry | `TestGoDriver_BoundedRowsSettleOnceThenHandBack` session-timeout and gate rows, indirectly |
| `withinLymBound` / `CountAtRow` over seeded records, the wake, and three entry-less failures | `TestGoDriver_BoundedRowsSettleOnceThenHandBack`, `TestGoDriver_WakeRestoresNoLymBound`, `TestGoDriver_ThirdAgentFailureAtARowIsSevere` |
| `classOf` keeping the bounded class on hand-back | `TestGoDriver_BoundedRowsSettleOnceThenHandBack` facts `Class` assertion |
| Board sync called once before the re-step | `TestGoDriver_BoundedRowsSettleOnceThenHandBack` `syncs` count |
| `BoardSync` failure hands back (`drive.go` `settleStop`) | none (finding 5) |
| `battencli` `driverDepsFor` wiring of `BoardSync` | none (finding 4) |
| `SetOwners` wrapping `ErrClaimPushRefused`, and keeping `ErrOwnerOriginUnreachable` for a claim | none (finding 1) |
| `fixerForkError` at the plan fixer and cold verify fixer spawns | none (finding 2) |
| `shedtransient.Class` mapping of the three new sentinels, and unreachable is no claim refusal | `TestClassAndMark` new rows (each wraps the bare sentinel with `fmt.Errorf`) |
| `ErrStrandGone` export | existing `shuttleengine` gate re-prompt tests (rename only) |
| `shedengine` StuckCause on the entry, and the fold only on equal causes | `TestStep_StuckCauseOnItsEntry` |
| `multillm` chair and writer causes (timeout, gate; none on accept error or missing outputs) | `TestMultiLLMProducer_MapsTheLeadResult`, `TestMultiLLMProducer_MapsAWriterThatEndedTheStep` (full-pointer equality) |
| `burlerfix` gate-attempts cause | none (finding 3) |
| Removed `TestGoDriver_HandBackClassOfAStop` "an exhausted bounce budget" row | its behaviour (class bounce-budget, settle orch, index) is still held by `TestGoDriver_BoundedRowsSettleOnceThenHandBack`'s budget row, no looser. Not a removed check. |

**Findings**

1. **MEDIUM, design.** `internal/boardengine/ownerset.go` `SetOwners`: no test pins that a claim push origin refuses, or one a held lock defers, returns an error matching `ErrClaimPushRefused`. No test pins that a claim whose push hits a transport failure keeps `ErrOwnerOriginUnreachable`.
   - Evidence: `internal/boardengine/ownerset_integration_test.go:344-352`. The push-failure rows send no `Claim`, and the claim rows at lines 224–240 have no push failure.
   - `internal/shedtransient/shedtransient_test.go:48` wraps the bare sentinel by hand, so it would pass even if `SetOwners` never wrapped it.
2. **MEDIUM, design.** `internal/websterengine/planfixer.go:172` and `internal/websterengine/verifyfixer.go:249`: no test reaches either spawn failure, or checks that `fixerForkError` (its multi-error `Unwrap`) satisfies `errors.Is(err, ErrFixerFork)` and keeps its own message.
   - The record's added entry asks that "the test pins the classification on a wrapped error reaching the row".
   - Evidence: `internal/shedtransient/shedtransient_test.go:47` wraps the sentinel with `fmt.Errorf`, not `fixerForkError`. A grep finds no test naming either spawn failure's message.
3. **LOW, design.** `internal/shedadapters/burlerfix.go:403`: the `StuckGateAttempts` cause on burler-fix's failed-gate Stuck is unpinned.
   - Evidence: `internal/shedadapters/burlerfix_test.go:239,445` assert only `GateSpans` and the reason, and no `StuckCause` appears in that file.
   - So removing the cause would silently drop burler-fix gate exhaustion from the gate-attempts row.
4. **LOW, design.** `internal/battencli/drive.go:382-386`: the `BoardSync` wiring is unpinned.
   - Evidence: the `required` map in `internal/battencli/driverdeps_test.go:65-83` lacks `BoardSync`.
   - An unwired seam removes the board-claim rows quietly, which is the only route by which batten's claim refusal gets its sync.
5. **LOW, design.** `internal/sheddriver/drive.go:424-427`: no test drives a `BoardSync` that fails and checks the hand-back with the "syncing the board before the re-step" rule and no re-step record.
   - Evidence: a grep for "syncing the board" in the tests finds nothing, and `lymsettle_test.go`'s `boardSync` always returns nil.
6. **LOW, design.** `internal/sheddriver/driverules_test.go`: D4's criterion asks that each row match by kind or field, not message text. Look-alike rows exist only for gate text and never-ready text.
   - There is no look-alike for a session-timeout reason with no cause (only `lymsettle_test.go`'s full-path row carries the cause).
   - There is none for lost-strand, fixer-spawn or claim-refusal text with no transient class.
   - Evidence: `driverules_test.go` diff lines 325–334.

Tool calls:
1. Grep of the tests for the new sentinels, causes, `BoardSync` and the sync-error text, plus a diff stat of the test files: the manifest held no test-side search.
2. Grep of the owner-write push-failure tests, the batten seam test, burler-fix's gate rows and the fixer-start tests: needed to check whether existing tests reach the changed raise sites.
3. Read of `driverdeps_test.go` 40–95, `burlerfix_test.go` 375–395 and `ownerset_integration_test.go` 320–360: needed the assertion shapes, not in the manifest.
4. Grep of `burlerfix_test.go` for pointer assertions, owner-write tests with `Claim:`, and the `stopidentity_test.go` test list: needed to confirm whether the cause and the claim push are asserted.
