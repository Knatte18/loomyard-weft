---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/shedengine/refusal_test.go#TestStatusWritesOutsideAStep_ClearTheRefusalKind
    summary: No shedengine test pins that a Halt Stuck's OutputPointer.HaltKind is persisted as the blocked status's halt_kind and that later writes clear it, though the driver's re-run and its restart bound rest on that record.
    fix: "In internal/shedengine/refusal_test.go, extend TestStatusWritesOutsideAStep_ClearTheRefusalKind so its seed also sets seed.HaltKind = \"budget-only\", and assert after each write (Goto, Relaunch, WriteFailedStop) that got.HaltKind is empty, beside the existing Refusal check. Add one table test beside TestStep_PersistsTheRefusalKindUntilTheNextWrite, for example TestStep_PersistsTheHaltKindUntilTheNextWrite, whose producer first returns Stuck with OutputPointer{Halt: true, HaltKind: \"budget-only\", Reason: \"landing stop: x\"} and then Done. Its rows: a Halt Stuck persists State blocked and HaltKind \"budget-only\"; a Stuck with Halt false and the same HaltKind persists none. After the producer is switched to Done, a second Step must leave HaltKind empty. Unverified: that each new assertion fails once the matching write in run.go, goto.go or failedstop.go stops setting or clearing the field. Check it by breaking each write once before committing."
  - id: F2
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/reportengine/timingstops.go:309
    summary: settlerOf credits a stop to the shed on a go-rule restep or verify-retry settle record, but not on the new go-rule landing-rerun record, so the timing report does not show the shed as the settler of a landing halt it re-ran.
    fix: "In internal/reportengine/timingstops.go, settlerOf, widen the go-rule condition to record.Action == shedrun.SettleRestep || record.Action == shedrun.SettleVerifyRetry || record.Action == shedrun.SettleLandingRerun. Also update the doc comment above it so its \"a go-rule restep record\" clause names the landing re-run too. Unverified: what movedOnBy returns today for such a stop, since the history label the driver's step records was not read."
  - id: F3
    severity: NIT
    class: consistency
    origin: lens:code-correctness
    location: internal/shedrun/intents.go#FinishCancel
    summary: "FinishCancel moves a blocked run to cancelled and keeps its halt_kind, so the claim in Status.HaltKind's doc (\"empty on every other write\") and in shedengine/doc.go (\"every other write clears it\") is not true of every status write."
    fix: "In internal/shedrun/intents.go, FinishCancel's mutate, add st.HaltKind = \"\" beside st.State = shedengine.StateCancelled, so a cancelled status carries no halt kind and the field's doc holds. Nothing reads the stale value today: the driver's re-run requires a blocked status at the stop's key."
---

### [MEDIUM] The engine's persistence and clearing of halt_kind is untested

**Location:** `internal/shedengine/refusal_test.go#TestStatusWritesOutsideAStep_ClearTheRefusalKind`

**Issue:** D5 makes the halt kind the run-state record the driver decides on, and a restarted driver reads it from the status file.
The diff writes it in `persistHalt` (`internal/shedengine/run.go:419-427`), clears it in `persistMarked` (`run.go:977`), `Goto` (`goto.go:159`), `Relaunch` (`goto.go:302`) and `WriteFailedStop` (`failedstop.go:91`).
No test under `internal/shedengine` reads `HaltKind`.
`TestGoDriver_LandingRerun` hands the driver a ready-made status (`landingStatus`), so neither the write nor the clears run in any test.
If the write broke, every landing halt would lose its kind and the re-run would stop firing with no test failing.
If a clear broke, a later blocked status would carry a stale kind, which corrupts the record the driver trusts.
The sibling `Refusal` field has exactly this written-and-cleared coverage in `internal/shedengine/refusal_test.go`, and the new field fits as an extension of those two tests.

### [LOW] The timing report does not credit a landing re-run to the shed

**Location:** `internal/reportengine/timingstops.go:309`

**Issue:** `settlerOf` returns `SettledByShed` for a go-rule `restep` or `verify-retry` settle record.
The diff adds `shedrun.SettleLandingRerun`, a go-rule record of a stop lym settled on its own.
It is missing from that condition, so the timing report falls through to `movedOnBy` for a re-run landing halt instead of naming the shed.
No other reader of the go-rule settle actions was left stale: `CountAtRow` deliberately leaves the re-run out of `lymSettles`, and `SettlementEventDraft` gained its case.

### [NIT] A cancelled status keeps its halt kind

**Location:** `internal/shedrun/intents.go#FinishCancel`

**Issue:** `FinishCancel` sets `State` to cancelled through `updateStatusIfPresent` and leaves every other field, `halt_kind` included (`internal/shedrun/intents.go:54-62`).
The new field's doc in `internal/shedengine/status.go` says it "is empty on every other write", and `internal/shedengine/doc.go` says "every other write clears it".
The behaviour is harmless, since `landingRerunDue` requires a blocked status at the stop's key, but the record and its doc disagree.

## Rejected

- Code-affected-set finding 1, that `contracts/specs/loom-status-spec.md` lacks a `halt_kind` line: the spec does not list the sibling Shed-owned keys `refusal`, `transient`, `entered_row` or `pending_by` either, so it is no exhaustive schema the diff left stale.
- Code-scope finding 1, that the re-run also fires at Parent-Align: D5's mechanism sets the kind at every halt `HandsBack` admits, which covers both rows, and its rule is "the driver's landing hand-back rule asks the `landing-rerun` row before it hands back", naming no row. The change description states that reading. The diff does nothing the record forbids.
- Code-tests NIT, that the `TransientHalt(HaltFixerSpent)` check in `TestGateHaltKind` sits outside the table: the assertion is correct and readable, and its place is no defect.
- Code-affected-set finding 2 is the same defect as the code-correctness NIT and is kept once, as F3.

## Holistic review

- The kind is set at every `LandingStopPrefix` halt at Parent-Align and Finalize, through `landingHalt`.
  - Owner halts, land-check halts, lock-wait reasons from `parentGuard.ensure`, and PR-Review halts carry none.
  - A merge fixer's escalate that the arbiter judges first carries none.
  - Every halting gate result is `Unjudged` or `BudgetOnly`, so `gateHaltKind` never returns empty on a halt.
  - A budget finding beside other failures is no halt, so it never reads as transient.
- The driver reads the typed kind from the status, never the reason text.
  - It asks `stopclass.Decide(stopclass.ActionLandingRerun, …)`, and reads the third-halt operator case through `stopclass.Settle`.
  - It compares no level of its own.
- At `halts` the row answers none, so every landing halt is handed back as before.
- The re-run leaves a go-rule `landing-rerun` settle record that `rerunInVisit` reads back.
  - So a restarted driver grants no second re-run in the same visit.
  - A goto or another row starts a new visit.
  - The re-run halt stays in history, so the third halt at the row still reaches the operator.
- The re-run's hub event goes through `boardengine.RecordEvents`, whose error the wiring ignores. So a failed append never fails the driver.
  - It carries class `lym-settle` and actor `hubevents.ActorLym`.
- `halt_kind` is `omitempty` and decodes empty from an older status.
- `drive.go` shrinks to its lowered ratchet entry of 1208, and the move of `appendToFile` is what keeps it within the ratchet.
- The `landingshed/doc.go` budget-only paragraph says a run at `full` takes one re-run, meeting the wording criterion.
- The change description's `one-way` door and `landing` blast radius cover the new status key and the driver row, which acts only on landing halts.
